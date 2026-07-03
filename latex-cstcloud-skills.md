
---

### Skill 1: `overleaf-api.md`

```markdown
---
name: overleaf-api
description: Overleaf REST API + WebSocket OT 完整操作手册（通用模板，不包含凭证）
allowed_users:
  - qqbot:
trigger: 当用户提到 Overleaf API、上传文件失败、修改文档内容、编译 PDF 时加载
related_skills:
  - latex-cstcloud
---

# Overleaf REST API — 完整操作手册

## ⚠️ 安全说明

**本 skill 不包含任何凭证。** 实际调用时，从以下来源获取认证信息：

1. **用户配置**：脚本从 `~/.overleaf/config` 或环境变量读取
2. **QQ 机器人会话**：用户在对话中临时提供（仅限私聊）
3. **绝不硬编码** Cookie / Token / 密码

## 认证方式

### 自动加载凭证（优先级）

```python
import os, json

def load_credentials():
    """按优先级加载凭证：环境变量 > 配置文件 > 用户输入"""
    # 1. 环境变量
    env_cookie = os.getenv('OVERLEAF_COOKIE')
    if env_cookie:
        return env_cookie

    # 2. 配置文件（无则跳过）
    config_path = os.path.expanduser('~/.overleaf/config')
    if os.path.exists(config_path):
        with open(config_path) as f:
            config = json.load(f)
            return config.get('cookie')

    # 3. 运行中由用户在安全上下文提供
    return None
```

### Cookie + CSRF Token 认证

```bash
# 从配置文件加载（避免暴露在命令历史）
COOKIE=$(python3 -c "import json; print(json.load(open('$HOME/.overleaf/config'))['cookie'])")

# 从项目页获取 CSRF Token（每次请求可能变化）
CSRF=$(curl -s "https://latex.cstcloud.cn/project/${PROJECT_ID}" \
  -b "$COOKIE" \
  | grep -oP 'ol-csrfToken" content="\K[^"]+')
```

**关键请求头**：
- `X-Csrf-Token: $CSRF` — 注意大小写
- `Content-Type: application/json`
- `Accept: application/json`

## API 端点速查

| 操作 | 端点 | 方法 | 说明 |
|------|------|------|------|
| **文档操作** | | | |
| 创建文档 | `/project/{id}/doc` | POST | `parent_folder_id: null` = 根目录 |
| 删除文档 | `/project/{id}/doc/{doc_id}` | DELETE | 返回 204 |
| 重命名文档 | `/project/{id}/doc/{doc_id}/rename` | POST | |
| 下载文档 | `/project/{id}/doc/{doc_id}/download` | GET | 返回纯文本 |
| **文件上传** | | | |
| 上传文件 | `/Project/{id}/upload` | POST | ⚠️ 大写 Project！需 `folder_id` |
| 上传 ZIP 建项目 | `/Project/new/upload` | POST | |
| **项目管理** | | | |
| 获取文档列表 | `/project/{id}/entities` | GET | |
| 获取元数据 | `/project/{id}/metadata` | GET | 提取 doc_id |
| 获取项目列表 | `/project` | GET | |
| 删除项目 | `/project/{id}` | DELETE | 🚨 危险操作！ |
| 编译 PDF | `/project/{id}/compile` | POST | |
| 设置编译器 | `/project/{id}/settings` | POST | xelatex/lualatex/pdflatex |
| **WebSocket 服务** | | | |
| Socket.IO 握手 | `/socket.io/1/` | POST | 参数 `projectId` |

## 修改文档内容的三种方案

### 方案 1：WebSocket + 上传 API（推荐，历史完整）

```python
import requests, json, time, re, os

def modify_via_upload(project_id, file_path, cookie):
    """
    通过上传 API 替换文件内容
    - project_id: Overleaf 项目 ID
    - file_path: 本地文件路径
    - cookie: 从安全存储加载的 Cookie
    """
    s = requests.Session()
    # 安全加载 Cookie（支持完整 cookie string 或 dict）
    if isinstance(cookie, str):
        s.cookies.update({
            kv.split('=', 1)[0]: kv.split('=', 1)[1]
            for kv in cookie.split('; ')
        })
    else:
        s.cookies.update(cookie)

    # Step 1: WebSocket 握手获取 root folder ID
    r = s.post(f'https://latex.cstcloud.cn/socket.io/1/',
               params={'projectId': project_id})
    sid = r.text.split(':')[0]

    # Step 2: 等待 joinProjectResponse
    s.get(f'https://latex.cstcloud.cn/socket.io/1/xhr-polling/{sid}',
          params={'projectId': project_id}, timeout=5)
    time.sleep(1.5)
    r = s.get(f'https://latex.cstcloud.cn/socket.io/1/xhr-polling/{sid}',
              params={'projectId': project_id}, timeout=5)

    # Step 3: 解析 rootFolder[0]._id
    root_folder_id = None
    root_doc_id = None
    for frame in r.text.split('\ufffd'):
        parts = frame.split(':', 3)
        if len(parts) > 3 and parts[0] == '5':
            evt = json.loads(parts[3])
            if evt.get('name') == 'joinProjectResponse':
                proj = evt['args'][0]['project']
                root_folder_id = proj['rootFolder'][0]['_id']
                root_doc_id = proj.get('rootDoc_id')
                break

    if not root_folder_id:
        raise Exception('获取根目录失败')

    # Step 4: 获取 CSRF Token + 删除旧文档
    csrf = re.search(
        r'ol-csrfToken" content="([^"]+)"',
        s.get(f'https://latex.cstcloud.cn/project/{project_id}').text
    ).group(1)

    if root_doc_id:
        s.delete(f'https://latex.cstcloud.cn/project/{project_id}/doc/{root_doc_id}',
                 headers={'X-Csrf-Token': csrf})

    # Step 5: 上传新文件
    filename = os.path.basename(file_path)
    size = os.path.getsize(file_path)
    with open(file_path, 'rb') as f:
        r = s.post(
            f'https://latex.cstcloud.cn/Project/{project_id}/upload',
            params={'folder_id': root_folder_id},
            headers={'X-Csrf-Token': csrf, 'Accept': 'application/json'},
            files={'qqfile': (filename, f, 'application/octet-stream')},
            data={'name': filename, 'qqtotalfilesize': str(size)}
        )
        return r.json()
```

### 方案 2：WebSocket OT 写入（直接修改内容）

```python
def modify_via_ot(project_id, doc_id, new_content, cookie):
    """
    通过 WebSocket OT 直接修改文档内容
    - project_id/dock_id: 目标文档
    - new_content: 新文档内容（完整）
    - cookie: 从安全存储加载
    """
    s = requests.Session()
    if isinstance(cookie, str):
        s.cookies.update({
            kv.split('=', 1)[0]: kv.split('=', 1)[1]
            for kv in cookie.split('; ')
        })

    # 1. WebSocket 握手 + joinDoc
    r = s.post(f'https://latex.cstcloud.cn/socket.io/1/',
               params={'projectId': project_id})
    sid = r.text.split(':')[0]
    s.get(f'https://latex.cstcloud.cn/socket.io/1/xhr-polling/{sid}',
          params={'projectId': project_id}, timeout=5)
    time.sleep(1.5)
    s.get(f'https://latex.cstcloud.cn/socket.io/1/xhr-polling/{sid}',
          params={'projectId': project_id}, timeout=5)

    # 2. joinDoc 获取版本号
    s.post(f'https://latex.cstcloud.cn/socket.io/1/xhr-polling/{sid}',
           params={'projectId': project_id},
           data=f'5:1+::{{"name":"joinDoc","args":["{doc_id}",-1,{{}}]}}',
           headers={'Content-Type': 'text/plain;charset=UTF-8'}, timeout=5)
    time.sleep(2)
    r = s.get(f'https://latex.cstcloud.cn/socket.io/1/xhr-polling/{sid}',
              params={'projectId': project_id}, timeout=10)
    v = json.loads(re.sub(r'^\d+\+?', '', r.text.split('6:::', 1)[1]))[2]

    # 3. ⚠️ 必须从 download endpoint 获取精确内容（不是 lines 拼接）
    exact = s.get(
        f'https://latex.cstcloud.cn/project/{project_id}/doc/{doc_id}/download'
    ).text

    # 4. applyOtUpdate
    ot = {
        "op": [{"d": exact, "p": 0}, {"i": new_content, "p": 0}],
        "v": v,
        "meta": {"source": "web"}
    }
    packet = (
        f'5:2+::{{"name":"applyOtUpdate","args":'
        f'["{doc_id}",{json.dumps(ot)}]}}'
    )
    s.post(f'https://latex.cstcloud.cn/socket.io/1/xhr-polling/{sid}',
           params={'projectId': project_id}, data=packet,
           headers={'Content-Type': 'text/plain;charset=UTF-8'}, timeout=5)
    time.sleep(3)
    return s.get(f'https://latex.cstcloud.cn/socket.io/1/xhr-polling/{sid}',
                 params={'projectId': project_id}, timeout=10)
```

### 方案 3：REST API 删除+创建（空文档）

仅创建空文档，不适合原地修改内容。

## 获取 doc_id

```bash
curl -s "https://latex.cstcloud.cn/project/${PID}/metadata" \
  -b "$(get_cookie)" \
  | python3 -c "import sys, json; print(list(json.load(sys.stdin)['projectMeta'].keys())[0])"
```

## 已知陷阱

1. **URL 大小写**：`/project/`（REST）vs `/Project/`（上传）
2. **`parent_folder_id`**：使用 `null`（JSON）表示根目录
3. **上传需要 `folder_id`**：从 WebSocket joinProjectResponse 获取
4. **CSRF 大小写**：`X-Csrf-Token`（C大写，srf小写）
5. **OT 删除文本**：必须从 download endpoint 获取，不能用 joinDoc 的 lines
6. **编译中文**：使用 `xelatex` 或 `lualatex`
7. **🚨 不要删除项目**：始终用上传或 OT 修改

## Socket.IO 0.9 协议参考

| 类型 | 格式 | 说明 |
|------|------|------|
| 心跳 | `2::` | 响应保活 |
| 事件 | `5:::{"name":"evt","args":[]}` | 无回调 |
| 事件+回调 | `5:ackId+::{"name":"evt","args":[]}` | 需 ack |
| Ack | `6:::ackId+[...]` | 回调结果 |

## 版本历史 API

- `GET /project/{id}/updates` — 更新历史
- `GET /project/{id}/latest/history` — 最新快照
- `GET /project/{id}/version/{v}/zip` — 下载历史版本
- `POST /project/{id}/flush` — 同步 OT 到历史
```

---

### Skill 2: `latex-cstcloud-config.md`

```markdown
---
name: latex-cstcloud
description: Overleaf (latex.cstcloud.cn) 中国科技云 — 项目列表与安全凭证管理
allowed_users:
trigger: 当用户提到 latex.cstcloud.cn、Overleaf、论文项目时加载
related_skills:
  - overleaf-api
---

# latex-cstcloud — Overleaf 访问配置

## 📌 凭证管理（重要）

### 方式一：环境变量（推荐）

在 Shell 配置文件（`~/.bashrc` / `~/.zshrc`）中添加：
```bash
export OVERLEAF_COOKIE='overleaf.sid=s%3A...; latex-session=...'
```

使用：
```bash
curl -b "$OVERLEAF_COOKIE" "https://latex.cstcloud.cn/project"
```

### 方式二：配置文件

创建 `~/.overleaf/config.json`（权限 600）：
```json
{
  "cookie": "overleaf.sid=s%3A...; latex-session=...",
  "base_url": "https://latex.cstcloud.cn",
  "user_email": "可选，用于提醒"
}
```

```bash
chmod 600 ~/.overleaf/config.json
```

### 方式三：脚本参数（临时）

```bash
python3 overleaf_upload.py --cookie "$OVERLEAF_COOKIE" --project-id xxx
```

### 获取 Cookie 的方法

1. 浏览器登录 https://latex.cstcloud.cn
2. F12 → Application → Cookies
3. 复制 `overleaf.sid` 和 `latex-session`
4. 组合格式：`overleaf.sid=值; latex-session=值`

### ⚠️ 安全规则

- **绝不硬编码** Cookie 到脚本/配置文件中
- **绝不分享** 包含真实 Cookie 的代码
- 配置文件必须设置权限 `chmod 600`
- Cookie 滚动过期，失效后需要重新获取
- 如怀疑泄露，立即在 Overleaf 退出所有活跃会话

## 常用只读操作

所有操作默认从环境变量或配置文件读取凭证。

| 操作 | 端点 | 示例 |
|------|------|------|
| 获取项目列表 | `/project` | `curl -b "$COOKIE" .../project` |
| 获取文件列表 | `/project/{id}/entities` | |
| 下载文档 | `/project/{id}/doc/{did}/download` | |
| 下载项目 ZIP | `/project/{id}/download/zip` | |
| 编译 PDF | `/project/{id}/compile` | POST |

## 完整 API 手册

写操作（创建、删除、上传、OT 修改）使用 **`overleaf-api`** skill：

```bash
skill_view(name='overleaf-api')
```

## 🛡️ 安全限制

- **只读操作**：自动放行（查看、下载、列表）
- **写操作**：必须用户明确说出操作关键字（"删除"、"修改"、"上传"、"替换"）
- **危险操作**（删除项目）：需二次确认
- **Cookie 保护**：仅限当前私聊会话使用，不记录日志

## 示例：获取项目列表

```bash
#!/bin/bash
# 安全加载凭证
COOKIE="${OVERLEAF_COOKIE:-$(python3 -c "
import json, os
try:
    with open(os.path.expanduser('~/.overleaf/config')) as f:
        print(json.load(f)['cookie'])
except:
    pass
")}"

if [ -z "$COOKIE" ]; then
    echo "错误：未设置 OVERLEAF_COOKIE 或 ~/.overleaf/config"
    exit 1
fi

curl -s "https://latex.cstcloud.cn/project" -b "$COOKIE" \
  | python3 -c "
import sys, json
for p in json.load(sys.stdin)['projects']:
    print(f\"{p['id']}: {p['name']}\")
"
```
```

---

## 🔐 迁移步骤

1. **撤销旧凭证**（如果你曾将原始文件分享给他人）：
   - 访问 https://latex.cstcloud.cn/user/settings
   - 点击 "Log out everywhere" 或 "Sessions" → 终止所有会话
   - 重新登录获取新 Cookie

2. **设置新凭证**：
   ```bash
   mkdir -p ~/.overleaf
   cat > ~/.overleaf/config.json << 'EOF'
   {
     "cookie": "你的新Cookie",
     "base_url": "https://latex.cstcloud.cn"
   }
   EOF
   chmod 600 ~/.overleaf/config.json
   ```

3. **测试**：
   ```bash
   export OVERLEAF_COOKIE="你的新Cookie"
   # 使用新 skill 中的脚本测试
   ```

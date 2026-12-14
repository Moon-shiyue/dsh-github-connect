# dsh-github-connect

**给 DeepSeek Harness 装上 GitHub 的手臂。** 对话框左下角一个按钮，连上你的 GitHub 账号，
之后 AI 就能用 `github_api` 工具读 Issue、开 PR、翻仓库、跑 Actions。

`MIT` · `DSH 0.3.0-rc.2` · `node ^24.22.3 || >=26.13.1` · 运行时仅 1 个依赖（undici）· 零构建

```
      ┌──────────────────────────────────────────────────────┐
      │  Ask anything…                                       │
      └──────────────────────────────────────────────────────┘
        +    Auto-review    ⬤ GitHub ●    Vision   Clip   Mic
                            └─────┬─────┘
                      the button this plugin adds
                      (● = connected, ○ = not connected)
```

- **零回调服务器**：走 OAuth 设备流，或直接粘贴 PAT。不经过任何第三方中转。
- **令牌只在本机**：存放在 `$DSH_HOME/.dsh-github-connect/auth.json`，不随插件目录更新而丢失。
- **打开即校验**：真实请求一次 GitHub 确认令牌有效，失效自动清除，网络异常不会误登出。
- **自带受信网络层**：自动继承系统代理与系统证书库，本地 TLS 拦截环境也能连。
- **零构建**：host 半是纯 ESM，client 半是纯 `__ModuleLoader__` 模块，没有打包步骤。

## 安装

前置：Node `^24.22.3 || >=26.13.1`（与 DSH 本体一致）。

### 桌面版（推荐）

**设置 → 插件 → 安装插件**，填 git 源：

```
github:Moon-shiyue/dsh-github-connect
```

装完**完全退出并重新打开应用**（profile 名是 `desktop`，见 `DSH_PROFILE`）。

### 命令行版

```powershell
# Windows
powershell -ExecutionPolicy Bypass -c "irm https://raw.githubusercontent.com/Moon-shiyue/dsh-github-connect/master/install.ps1 | iex"
```
```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/Moon-shiyue/dsh-github-connect/master/install.sh | bash
```

脚本会依次：选定 profile → 取源码 → `pnpm install` → 注册进 profile → 打印重启方式。
重复执行是安全的（幂等，会顺带更新代码）。也可以用命令直接装：

```powershell
dsh plugin --profile web add github:Moon-shiyue/dsh-github-connect
dsh --dump-config --profile web   # 应能看到 dsh-github-connect 这一行
```

### 更新与卸载

```powershell
cd $HOME\.dsh\profiles\desktop
pnpm update dsh-github-connect     # 或重装：pnpm add github:Moon-shiyue/dsh-github-connect
```
```powershell
dsh plugin --profile web remove dsh-github-connect
```

已装副本不会自动跟随上游，升级宿主或本插件后都要**重开应用**。改 client 代码刷新页面即可，
改 host 代码（`lib/index.js`、`lib/net.js`）必须重启宿主。

## 连接

点左下角 **GitHub** 按钮，二选一：

| 方式 | 步骤 | 适合 |
|---|---|---|
| **设备流** | 填自己的 OAuth App Client ID（[settings/developers](https://github.com/settings/developers) 新建，回调地址留空）→ 点「开始连接」→ 在打开的页面输入验证码 | 长期使用、可随时 revoke |
| **PAT** | 粘贴 fine-grained token | 只想用几分钟 |

设备流用的 Client ID 是**你自己的** App：插件不内置任何作者的 OAuth App，授权只发生在
"你的 App ↔ 你的账号"之间。新版 `Ov23…`、旧版 20 位十六进制、GitHub App 的 `Iv1.xxx`
三种形态都接受，格式仍由 GitHub 最终裁决。

默认 scopes：`repo gist read:org workflow`，面板里可改。

## 用起来

连接后直接说人话：

> 把我账号里的 open issues 列出来
> 给 Moon-shiyue/xxx 提个 issue，标题「…」，正文「…」
> 看看最近哪个 workflow 挂了

AI 侧拿到的是 `github_api(method, path, body?)` 工具，`path` 相对 `https://api.github.com`，
支持查询串：

```
GET /user/repos?per_page=100&sort=updated
GET /search/issues?q=repo:owner/name+is:issue+is:open
POST /repos/owner/name/issues   {"title": "…", "body": "…"}
```

路径只允许 URL 安全字符、必须落在 `https://api.github.com` 上（`..`、空格、`#` 一律拒绝），
响应体超过 60000 字符会截断。未连接时调用返回 401 结构错误，模型会提示你先授权。

## 配置

在 profile 的 `cordis.patch.yml` 里给该行加 `config`：

```yaml
- id: dsh-github-connect
  name: dsh-github-connect
  config:
    proxy: http://127.0.0.1:7890   # auto（默认）| direct | http(s)://host:port
    noProxy:                        # 额外豁免的主机
      - localhost
    authFile: D:\secrets\gh.json    # 把凭据放到别处
    maxBodyChars: 60000             # github_api 响应截断长度
```

## 网络与代理

`lib/net.js` 是一层独立的受信网络层（undici），**默认开箱即用**，多数人不需要配置：

| 环节 | 行为 |
|---|---|
| 代理解析 | `config.proxy` → `HTTPS_PROXY`/`HTTP_PROXY`/`ALL_PROXY`（含小写）→ Windows 系统代理（WinINET 注册表）→ 直连 |
| NO_PROXY | 环境变量与 `noProxy` 都生效，支持 `*`、`host:port`、`.domain`；默认豁免 `127.0.0.1`/`localhost`/`::1` |
| 证书 | Windows 导出系统根证书，缓存 30 天；macOS/Linux 读标准 CA 包路径 |
| 失败 | 任一步异常都回退到 Node 默认 fetch，插件不会因此崩溃 |

`.github-ca-cache.pem` 是本机生成的证书缓存（已 gitignore），换机器自动重建，删了也无妨。

## 安全

- 令牌只发往 `api.github.com`；client↔host 走本机同源路由，带 Origin 校验，跨源写操作直接 403。
- 凭据位置：`$DSH_HOME/.dsh-github-connect/auth.json`（Windows 默认
  `C:\Users\<你>\.dsh\.dsh-github-connect\auth.json`）。**别分享这个文件。**
- 0.1.x 曾把凭据放在插件目录，0.2.0 起会自动迁移到 home 并清空旧文件 ——
  这样 `pnpm` 替换包目录也不会丢连接。
- 断开连接只删本地凭据；想彻底失效，请同时去 GitHub 的 Settings → Applications / Tokens revoke。
- PAT 请用 fine-grained 最小权限。

## 常见问题

<details>
<summary><b>Token 明明是对的，却报「Token 无效」</b></summary>

先看报错里的具体原因，而不是只看结论：

- `Bad credentials`：令牌确实被拒（过期 / 撤销 / 复制时多了空格或少了字符）。
- `UNABLE_TO_VERIFY_LEAF_SIGNATURE`、`ECONNRESET`、`ETIMEDOUT`：本机在 TLS 拦截或必须走代理。
  插件的网络层会自动读系统代理与系统证书库，重启宿主后一般就好了；仍然不行再手动配 `proxy`。
- `404` + fine-grained token：该 token 没有 Metadata 读权限。
</details>

<details>
<summary><b>桌面版装完没反应</b></summary>

桌面版 profile 名是 `desktop`，别装进 `web`。装完必须**完全退出应用**再打开（不是关窗口）。
宿主升级到 DSH 0.3 之后，已装副本不会自动跟随，需要跑一次 `pnpm update dsh-github-connect`。
</details>

<details>
<summary><b>为什么设备流要我自己申请 Client ID？</b></summary>

为了让这个插件保持便携与无信任负担：没有作者托管的 App，也就没有作者的凭据能被滥用或下线。
</details>

## 目录结构

```
dsh-github-connect/
├── package.json          # dsh.bundle / dsh.client 声明；peer 仅 @deepseek-ai/cordis
├── cordis.patch.yml      # bundle patch：insert 一行
├── lib/
│   ├── index.js          # host 半：设备流 / PAT / 凭据 / 路由 / github_api 工具
│   ├── net.js            # 受信网络层：代理解析 + 系统 CA
│   └── client.js         # client 半：左下角按钮 + 连接面板（portal 到 body）
├── tests/smoke.mjs       # 冒烟测试
└── install.ps1 / .sh     # 一键安装
```

## 开发

```powershell
node --check lib/index.js; node --check lib/client.js; node --check lib/net.js
node tests/smoke.mjs
```

冒烟测试会看环境自动选分支：已连接时跑真实令牌链路（查询串、坏路径、verify、代理、CA），
未连接时跑无凭据链路。想跑纯粹的未连接分支，指一个临时 home 就行：

```powershell
$env:DSH_HOME = Join-Path $env:TEMP ('dsh-smoke-' + [guid]::NewGuid()); node tests/smoke.mjs
```

MIT License © dsh-github-connect contributors

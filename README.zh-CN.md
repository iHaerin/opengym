<div align="center">

[English](README.md) · **简体中文**

本仓库为 [iHaerin/opengym](https://github.com/iHaerin/opengym)，项目源自 [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym)。本文是上游 README 的简体中文译本；官方发布、下载与社区链接仍指向上游项目。

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/readme/hero-light.png">
  <img src="assets/readme/hero-dark.png" alt="openGym：由你自己托管的健身记录应用" width="100%">
</picture>
</p>

<a href="https://discord.gg/e62jY6fwVb"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Finvites%2Fe62jY6fwVb%3Fwith_counts%3Dtrue&query=%24.approximate_member_count&suffix=%20members&label=Discord&logo=discord&logoColor=white&style=flat-square&labelColor=0c0e12&color=a3e635" alt="Discord"></a>
<a href="https://github.com/DuarteSantos8/openGym/stargazers"><img src="https://img.shields.io/github/stars/DuarteSantos8/openGym?logo=github&logoColor=white&label=stars&style=flat-square&labelColor=0c0e12&color=a3e635" alt="Star 数"></a>
<a href="https://github.com/DuarteSantos8/openGym/releases"><img src="https://img.shields.io/github/v/release/DuarteSantos8/openGym?label=release&style=flat-square&labelColor=0c0e12&color=a3e635" alt="发布版本"></a>
<a href="https://github.com/DuarteSantos8/openGym/releases"><img src="https://img.shields.io/github/downloads/DuarteSantos8/openGym/total?label=downloads&style=flat-square&labelColor=0c0e12&color=a3e635" alt="下载量"></a>
<a href="https://github.com/DuarteSantos8/openGym/actions/workflows/test.yml"><img src="https://img.shields.io/github/actions/workflow/status/DuarteSantos8/openGym/test.yml?branch=main&label=tests&style=flat-square&labelColor=0c0e12&color=a3e635" alt="测试状态"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-a3e635?style=flat-square&labelColor=0c0e12&color=a3e635" alt="AGPL-3.0"></a>

<a href="https://apps.apple.com/app/id6822275400"><img src="website/app-store-badge.svg" alt="在 App Store 下载" height="40"></a>
<a href="https://github.com/DuarteSantos8/openGym/releases/latest"><img src="assets/readme/badge-android.svg" alt="下载 Android APK" height="40"></a>
<a href="docs/SELF_HOSTING.md"><img src="assets/readme/badge-selfhost.svg" alt="使用 Docker 自托管" height="40"></a>

<a href="https://trendshift.io/repositories/88268?utm_source=repository-badge&amp;utm_medium=badge&amp;utm_campaign=badge-repository-88268" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/repositories/88268" alt="DuarteSantos8%2FopenGym | Trendshift" width="250" height="55"/></a>
<a href="https://trendshift.io/repositories/88268?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-88268" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/88268/weekly?language=JavaScript" alt="DuarteSantos8%2FopenGym | Trendshift" width="250" height="55"/></a>

[官网](https://opengym.ch) · [在线演示](https://ihaerin.github.io/opengym/#/home) · [路线图](ROADMAP.md) · [更新日志](CHANGELOG.md)

<a href="https://buymeacoffee.com/duartesantos"><img src="assets/readme/badge-coffee.svg" alt="请我喝杯咖啡" height="40"></a>
<a href="https://ko-fi.com/opengym"><img src="assets/readme/badge-kofi.svg" alt="在 Ko-fi 支持 openGym" height="40"></a>

</div>

## 为什么选择 openGym

大多数健身应用把你的数据保存在它们的服务器上，引导你购买订阅，或者随着公司倒闭而消失。
openGym 运行在你自己的设备上，把数据保存在由你掌控的文件夹里，也允许你自行派生和修改。
同时，它仍然具备现代应用的体验：可以安装到主屏幕、使用通行密钥登录、离线使用，并在手机和笔记本电脑之间同步。

无需在别人的服务器上注册账号，没有订阅、广告或遥测。执行一次 `docker compose up` 就能运行。

如果想先体验再安装，可以打开[浏览器在线演示](https://ihaerin.github.io/opengym/#/home)，它是真实应用，预置了示例数据。

## 功能

**制定计划**

- 为一周中的各天安排训练计划。动作库包含**超过 5,600 个动作**及动画演示，支持搜索，
  也可以在身体图上按肌群浏览，并根据你拥有的器械筛选。
- 内置四种入门计划：推／拉／腿（Push/Pull/Legs）、上肢／下肢（Upper/Lower）、全身（Full Body）和 5×5。
  它们会作为普通训练计划载入，可以自由编辑。
- 计划页面中的每次训练和首页中的今日训练都带有小型身体图，并高亮所涉及的肌群，
  因此打开训练前就能看出腿部训练日练哪些部位。
- 可以把某次训练移到其他日期，而不改变每周计划。每周从星期一还是星期日开始，由你选择。
- 也可以完全不按星期安排，改用**轮换计划**（A、B、C、A……）：不论这周如何安排，
  下次训练就是尚未完成的下一项。
- 支持超级组、热身组、递减组、休息暂停组、计时动作（平板支撑、悬垂、负重行走）、
  按时间和速度记录有氧训练、为每个动作设置休息时间，以及预先安排减量训练。
- 可以创建自己的动作，并附上照片、GIF 或短视频。上传前会在设备端移除位置数据。

**进行训练**

- 引导式训练：自动开始今日训练，以上次记录预填重量，组间运行休息计时器，并在训练中检测个人纪录（PR）。
  休息日会提示下一次训练的时间。
- 简洁的训练界面：每个动作使用一个菜单，点击组号即可打开该组菜单，支持卡片或列表视图。
  如果喜欢原来的成排按钮，可以在设置中切换回来。
- 可选显示 RIR（剩余可完成次数）或 RPE（主观用力程度）一栏，以颜色区分，并为各级提供易懂的说明。
- 根据你拥有的杠铃片，计算直杠、EZ 曲杆、六角杠和史密斯机的配重。
  在多个场所训练时，每个健身房都可以分别保存杠铃片、哑铃、杠铃和器械配重片，
  手机也可以自动切换到你刚进入的健身房。
- 自重动作会识别为无额外负重：记录次数即可，使用负重腰带时也可以添加重量。
- 弓步、单臂等动作支持分别记录两侧次数。训练时屏幕保持常亮，休息计时结束时还可以闪烁屏幕，
  适合嘈杂的健身房。
- 将某组向左滑动即可删除，并可撤销；向右滑动即可复制。金字塔组可以逐组设置次数和休息时间，
  通过滚轮选择最长 15 分钟内的任意休息时长，也可以完全关闭计时。
- 器械被占用时，可以一键换成预设的备用动作，并保留原位置的组数和次数。
  可以按器械的真实配重片设置重量，包括不规则的重量间隔，进阶时也会遵循这些设置。
- 本次训练的训练容量会在进度条末端实时显示。

**追踪进步**

- 按训练计划或单个动作设置进阶规则：线性进阶、Greyskull LP、在可见次数区间内进行双重进阶、
  三重进阶（先增加次数，再增加组数，最后增加负重），或者延长时间。
  每个目标都会解释为什么设为该数值；未完成目标次数时不会增加负重，停滞时会触发减量。
- 为每个动作估算 1RM（一次最大重量）并显示趋势曲线，提供结构平衡比例（Poliquin、Thibaudeau、ATG）
  和全年活动热力图。
- 肌群图支持三种模式：训练容量分布、仍在恢复的肌群，以及尚未训练的肌群。
- 体重图显示目标线、每周变化速度，以及可选的减重、增重或维持范围；
  进度照片按时间轴排列，支持前后对比滑块。
- 查看举起的重量占自身体重的百分比，以及历次训练累计举起的总重量。
- 可以事后编辑任意已保存的训练、补录纸上记录的训练，或者调整训练日期。
  纪录会根据更正后的历史重新计算。

**账号与数据**

- 支持通行密钥（Face ID、Touch ID、指纹），每个用户档案的数据在设备间同步。
  每个实例可以单独开启密码登录；新设备可通过一次性代码或二维码配对。
- 两台设备同时编辑时，会逐字段合并，而不是相互覆盖，详见[同步原理](#同步原理)。
- 可导入 FitNotes、Strong、Hevy（CSV 或 API 密钥）以及 Apple 健康导出的体重数据。
  可以把全部数据导出为一个 JSON 文件，或把训练和身体数据导出为电子表格（CSV）。
- 将训练计划分享为一个小文件，或者打印为 PDF。
- 可选的管理员面板，支持仅凭邀请注册和活动日志。
- 支持 26 种语言，包括从右向左书写的阿拉伯语、波斯语，以及繁体中文。
  大多数语言也翻译了动作名称和动作说明。

**手机与手腕上的训练体验**

- iPhone、iPad 和 Android 应用既可独立使用（无需服务器、无需账号），也可连接你自己的服务器。
  支持通知栏休息计时器、提醒，以及与 Health Connect 或 Apple 健康双向交换数据：
  导出训练记录，导入体重记录和每组心率。
- 默认关闭的健身房提醒：走进你保存的某个健身房时，手机会提醒你点击开始。
  每天最多提醒一次，训练后不再提醒；健身房位置只保留在手机上。
- Apple Watch 应用：使用数码表冠标记完成的组，直接在手腕上记录 RPE 或 RIR，
  提供全屏休息倒计时、每组心率、防止误碰表冠的锁定按钮，以及表盘复杂功能。
  没有手表也可以在 iOS 26 上使用 AirPods Pro 3 记录心率。
- iPhone 上的小组件和实时活动：无需打开应用，就能在锁屏上记录一组、跳过休息或切换到下一个动作。

**只保留你需要的功能**

- [模块](docs/MODULES.md)：在设置 → 模块中开启或关闭应用的整块功能，从“只训练”到“全部功能”自由选择。
  身体、健康、激励、教练、季节主题等模块关闭后会完全隐藏，数据不会删除。

**默认关闭的可选扩展**

- [AI 教练](docs/AI_COACH.md)可以起草一周训练计划，之后根据你的记录建议调整，并回答训练相关问题。
  每次修改都由你批准。它可以运行在你的服务器上，也可以仅在手机上运行，
  使用你自己的服务商密钥（Anthropic、OpenAI、Gemini，或任意兼容 OpenAI 的端点，包括 Ollama）。
- [MCP 服务器](mcp/README.md)让 Claude Desktop 等助手回答有关训练历史的问题，
  也可以记录你口述的训练。它在本地运行，不包含在 Docker 构建中。
- [集成](docs/INTEGRATIONS.md)集中管理：Apple 健康、Health Connect（通过它们接入 Garmin、Fitbit、Withings 等），
  数据导入，以及在你完成训练、创下纪录或称重时，向 Home Assistant、n8n 或 ntfy 发送的带签名 webhook。

各个版本的完整变更见[更新日志](CHANGELOG.md)。

## 快速开始

需要安装支持 Compose 的 [Docker](https://docs.docker.com/get-docker/)。

```bash
git clone https://github.com/iHaerin/opengym.git
cd opengym
cp .env.example .env
docker compose pull      # 预构建镜像，支持 amd64 + arm64；从源码构建时可跳过
docker compose up -d
```

在 Windows PowerShell 中，也可以使用以下命令代替 `cp .env.example .env`：

```powershell
Copy-Item .env.example .env
```

打开 <http://localhost:8080>，点击 **Create profile（创建档案）** 即可开始使用。
动作动画已包含在镜像中，无需额外下载。

如果希望在手机上使用通行密钥访问，需要通过域名和 HTTPS 提供服务，只需修改 `.env` 中的两行配置。
[自托管指南](docs/SELF_HOSTING.md)介绍了 Cloudflare Tunnel、Caddy、Traefik 和 nginx 的设置，
另外还有[局域网 HTTPS](docs/SELF_HOSTING_HTTPS.md)、[在 Mac 上搭配 Tailscale](docs/SELF_HOSTING_MAC.md)
和 [Kubernetes](docs/SELF_HOSTING_KUBERNETES.md) 的独立指南。

> [!NOTE]
> 上游使用同一标签将镜像发布到 `ghcr.io/duartesantos8/opengym-{api,web}`
> （`docker-compose.yml` 默认拉取的来源）和 `registry.gitlab.com/duartesantos8/opengym/{api,web}`。
> 如果偏好 GitLab 镜像仓库，可以替换 `image:` 行；也可以运行 `docker compose up -d --build` 在本地构建。
> 无论哪种方式，宿主机都不需要安装 Node。

<details>
<summary><b>配置参考</b>（全部通过 <code>.env</code> 设置）</summary>

| 变量 | 用途 | 默认值 |
|---|---|---|
| `RP_ID` | 通行密钥绑定的主机名 | `localhost` |
| `ORIGIN` | 应用对外提供服务的完整 URL | `http://localhost:8080` |
| `WEB_PORT` | Web 界面映射到宿主机的端口 | `8080` |
| `NGINX_PORT` | Web 容器内部监听的端口 | `80` |
| `BACKEND` | `/api` 代理到的 API 服务名称 | `api` |
| `PORT` | API 监听的端口；Web 容器也代理到这一端口 | `3000` |
| `RP_NAME` | 通行密钥提示框中显示的名称 | `openGym` |
| `SESSION_DAYS` | 登录有效期，单位为天 | `90` |
| `ADMIN_UIDS` | 可访问管理员面板的用户 ID，以逗号分隔 | *（无）* |
| `FIRST_USER_ADMIN` | `1`：空实例中第一个创建的用户档案成为管理员 | *（关闭）* |
| `INVITE_ONLY` | 创建档案需要邀请码 | *（关闭）* |
| `ALLOW_GUEST` | 提供“无需账号继续使用”；设为 `0` 时必须创建档案 | *（开启）* |
| `PASSWORD_LOGIN` | 在通行密钥之外提供用户名和密码登录 | *（关闭）* |
| `TRUST_PROXY` | 允许登录限流机制从代理请求头读取客户端地址 | `docker-compose.yml` 中为 `1` |
| `AUDIT_LOG` | 记录登录和管理员操作；`0` 表示不记录 | *（开启）* |
| `AUDIT_MAX` | 活动日志保留的事件数；`0` 表示不限制 | `5000` |
| `AUDIT_DAYS` | 活动日志保留天数；`0` 表示只按 `AUDIT_MAX` 限制 | `90` |
| `AUDIT_IP` | 记录调用方地址：`off`、`net`（仅网段）或 `full` | `off` |
| `ALLOWED_PRIVATE_IPS` | 允许推送端点解析到的私有地址（用于 FakeDNS、分视 DNS）：以逗号分隔的 IP、`a-b` 地址范围或 CIDR 网段 | *（无）* |
| `INTEGRATIONS` | 启用的服务器集成，以逗号分隔：`webhook`（见[集成](docs/INTEGRATIONS.md)） | *（无）* |
| `INTEGRATIONS_ALLOW_LAN` | `1`：允许 webhook 访问家庭网络（如 Home Assistant），包括 HTTP；仍不允许回环地址 | *（关闭）* |
| `VAPID_SUBJECT` | 随推送通知发送的联系 URL | 你的 `ORIGIN` |
| `API_TARGET` | 要构建的 API 镜像：`default`，或包含 Claude Agent SDK 和 Codex CLI 的 `coach` | `default` |
| `COACH_DISABLED` | `1` 强制关闭整个实例的 AI 教练 | *（未设置）* |
| `COACH_EFFORT` | Claude（Anthropic）教练服务商的推理强度：`low`、`medium`、`high`、`xhigh` 或 `max` | 模型默认值 |

推送通知密钥会在首次运行时生成到 `./data/vapid.json`。
容器内的 `DATA_DIR` 固定为 `/data`，并映射到宿主机的 `./data`；需要调整位置时应修改卷映射，而不是该变量。
[自托管指南](docs/SELF_HOSTING.md)详细介绍了每个选项。

</details>

## 手机应用

同一套代码通过 Capacitor 构建手机应用。可以独立使用（数据全部留在手机上，无需账号），
也可以连接你自己的服务器进行同步。

| 平台 | 获取方式 |
|---|---|
| **iPhone 和 iPad**，包含 **Apple Watch** 应用 | 在所有 App Store 国家或地区的 [App Store](https://apps.apple.com/app/id6822275400) 下载 |
| **Android** | 从[最新发布版本](https://github.com/DuarteSantos8/openGym/releases/latest)或 [opengym.ch](https://opengym.ch) 下载已签名 APK，提供三种规格：**Standard**（`openGym-X.Y.Z.apk`，180 px 动画，约 315 MB）、**Plus**（`openGym-Plus-X.Y.Z.apk`，240 px，约 424 MB）和 **HD**（`openGym-HD-X.Y.Z.apk`，360 px，约 760 MB）。应用会自动更新，并保持你选择的规格 |
| **Google Play** | 正在封闭测试：Google 要求先完成 12 名测试者连续 14 天的测试，才允许向所有人开放。加入[测试者群组](https://groups.google.com/g/opengym-testers/about)，然后[选择加入测试](https://play.google.com/apps/testing/ch.duartesantos.opengym)。可以直接覆盖安装 APK，并保留数据 |
| **Wear OS 手表**（测试版） | 随 Google Play 测试一起提供：Google 完成手表应用审核后，Galaxy Watch、Pixel Watch 等手表的 Play 商店中就会出现“openGym Beta”。详见 [docs/WEAR_OS.md](docs/WEAR_OS.md) |

每个 APK 旁都附有对应的 `.sha256` 文件。APK 与 Play 商店应用共用同一签名密钥，
因此可以在它们之间切换，或在 Standard、Plus 和 HD 之间切换，而不丢失数据。
更多细节、自行构建和连接服务器的方法见 [docs/MOBILE.md](docs/MOBILE.md)。

## 工作原理

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/architecture-dark.png">
  <img src="docs/diagrams/architecture.png" alt="架构：手机通过 HTTPS 连接 nginx（web），后者提供应用并将 /api 代理到 Node API；API 将 JSON 存储在 ./data 中。动作媒体包含在 Web 镜像内；AI 教练和 MCP 服务器均为可选组件。" width="520">
</picture>
</p>

- **`frontend/`** 使用 React 19 和 Vite（React Router、Zustand），在 Docker 内构建为静态文件。
- **`api/`** 使用原生 `node:http`，只有三个依赖：用于通行密钥的 `@simplewebauthn/server`、
  用于通知的 `web-push`，以及用于 AI 教练调用服务商的 `undici`。所有数据都以 JSON 形式存储在 `./data` 下。
- **`web/`** 构建前端并通过 nginx 提供服务，同时代理 `/api`，使整个应用处于同一个源下，满足通行密钥的要求。

[架构概览](docs/ARCHITECTURE.md)提供更详细的说明，以及前端、同步、动作媒体和手表的相关图示。

训练逻辑（进阶规则、1RM、如何读取已记录的训练）以纯函数形式位于 `frontend/src/lib/`，
测试也放在相邻位置。HTTP API 以 OpenAPI 规范记录在 [`api/openapi.yaml`](api/openapi.yaml) 中，
也可以在 [opengym.ch/api.html](https://opengym.ch/api.html) 浏览。

### 同步原理

每个用户档案的数据是一份带服务器修订号的文档。设备发送修改时，会同时提交它上次看到的修订号；
如果期间另一台设备写入了数据，服务器会拒绝本次写入并返回当前文档，让设备合并后重试。
每一项修改都带有自己的时间标记，精确到单个设置或训练计划字段，因此合并时会保留各字段的最新修改，
已经删除的内容也不会被重新恢复。

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/sync-dark.png">
  <img src="docs/diagrams/sync.png" alt="同步：设备携带上次看到的修订号保存；如果期间有其他设备写入，服务器返回 409 和当前文档，设备合并后再次保存。" width="560">
</picture>
</p>

断开连接或退出登录时，尚未传到服务器的数据不会被丢弃。应用离线工作时会显示提示横幅。

### 你的数据

所有数据都保存在宿主机的 `./data` 中：

| 文件 | 内容 |
|---|---|
| `db.json` | 用户档案和通行密钥的公开数据 |
| `db.json.bak` | 上一个有效 `db.json` 的副本，主文件无法读取时使用 |
| `state-<user>.json` | 每个用户的训练计划、训练记录、体重和设置 |
| `audit.log` | 管理员活动日志，默认不记录 IP 地址，除非你主动开启 |
| `secret` | 会话 Cookie 的签名密钥 |

备份 `./data` 就备份了全部数据。通行密钥的私钥从不会传到服务器，
而是留在手机的安全硬件或密码管理器中。

## 文档

[文档索引](docs/README.md)按读者需求整理了各类指南，最常用的内容如下：

| 我想要 | 阅读 |
|---|---|
| 快速找到答案 | [常见问题](docs/FAQ.md) |
| 搭建自己的实例 | [自托管](docs/SELF_HOSTING.md) |
| 使用 Android 或 iPhone 应用 | [手机应用](docs/MOBILE.md) |
| 从其他应用迁移历史记录 | [数据导入](docs/DATA_IMPORTS.md) |
| 开启 AI 教练 | [AI 教练](docs/AI_COACH.md) |
| 贡献代码 | [贡献指南](CONTRIBUTING.md) |
| 报告安全问题 | [安全说明](SECURITY.md) |

## 路线图

大约每一至两周发布一个版本，每次发布包含届时已经通过测试的改动。
完整计划见 [ROADMAP.md](ROADMAP.md)，相关问题收录在 [GitHub 里程碑](https://github.com/DuarteSantos8/openGym/milestones)中。

| 版本 | 时间 | 主题 |
|---|---|---|
| v1.4.0 | 2026 年 10 月已发布 | 包含 5,632 个动作的新动作数据库，以及两轮社区贡献 |
| v1.4.1 | 2026 年 10 月已发布 | v1.4.0 的问题修复 |
| v1.4.2 | 2026 年 10 月已发布 | App Store、Apple Watch、小组件、三种 APK 规格 |
| v1.4.3 | 2026 年 10 月已发布 | 万圣节与社区版本：健身房提醒、健康数据回读、手表升级、CSV 导出 |
| v1.4.4 | 2026 年 11 月已发布 | 训练方案、全新外观、模块、带教程的引导、AirPods 心率、按动作选择 kg 或 lb、Google Play 封闭测试和 Wear OS 测试版 |
| v1.4.5 | 2026 年 11 月已发布 | 三类手表界面重新设计并共用一个休息计时器、Garmin 商店发布、循环训练、实时小组件、可执行操作的教练、教练与健身房、OIDC、社区资料库 |
| v1.4.6 | 2026 年 12 月 | Google Play 全面开放、F-Droid、Wear OS 结束测试、从手表记录组标记和卡路里、训练计划文件夹、等待审核的修复 |
| 后续 | 日期仅为估计 | 完善进阶引擎、账号、皮肤、更多集成、数据库存储 |

## 社区

- **[Discord](https://discord.gg/e62jY6fwVb)**：发布公告、自托管帮助和即时交流，通常也是最快得到回答的地方。
- **[Discussions](https://github.com/DuarteSantos8/openGym/discussions)**：适合提问和讨论想法，方便后来的人通过搜索找到。
- **[Issues](https://github.com/DuarteSantos8/openGym/issues)**：用于可复现的问题和已达成共识的工作。
  登录问题几乎总是由 `RP_ID`／`ORIGIN` 不匹配造成，[自托管指南](docs/SELF_HOSTING.md)介绍了处理方法。
- 欢迎提交 **[Pull requests](https://github.com/DuarteSantos8/openGym/pulls)**；请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

<a href="https://github.com/DuarteSantos8/openGym/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=DuarteSantos8/openGym&max=60" alt="贡献者">
</a>

### 代码托管位置

GitHub 是项目的主仓库。[gitlab.com/DuarteSantos8/opengym](https://gitlab.com/DuarteSantos8/opengym)
是镜像，每次向 `main` 推送或发布版本标签时，都由 GitHub Actions 工作流更新。
保留它是因为 GitLab CI 会为其镜像仓库构建多架构镜像和软件物料清单（SBOM）；
APK 则在发布机器上构建、签名，并附加到 GitHub Release。不会在 GitLab 手动合并代码。
更新日志中的 `!NN` 指的是项目于 2026 年 8 月和 9 月托管在 GitLab 期间的合并请求。

## openGym 的开发方式

有些人问过这个问题，因此在这里说明：**openGym 使用 Anthropic 的编程代理
[Claude Code](https://claude.com/claude-code) 进行开发**。相当一部分代码、测试和文档是在 Claude Code
会话中起草的，仓库中的 [`CLAUDE.md`](CLAUDE.md) 提供了这些会话开始时使用的项目背景。

这意味着：

- **由人决定并发布。** 纳入什么、审核和合并什么，以及每次版本发布，都由维护者决定。
  添加版本标签前，会在预发布实例和真实手机上测试改动。
- **测试约束逻辑。** 训练逻辑有单元测试覆盖，拉取请求会在 CI 中运行前端、API 和 MCP 测试套件。
  无论代码由谁或什么工具编写，这些检查都用于防止看起来合理但实际上错误的实现。
- **应用本身不需要大语言模型。** 默认安装不会调用任何 AI 服务。
  AI 教练和 MCP 服务器都需要主动启用，教练也只会使用你自己的密钥，与你配置的服务商通信。

社区拉取请求由各自作者编写，作者可以使用自己喜欢的工具，审核标准相同。

## 赞助商

**[ElfHosted](https://store.elfhosted.com/product/opengym/?utm_source=opengym&utm_medium=github&utm_campaign=opengym-sponsor)**
赞助 openGym。如果不想自己运行服务器，ElfHosted 可以为你运行私有 openGym 实例，数据仍然属于你。
无需设置 Docker 或 HTTPS，包含无需 API 密钥的 AI 教练，并负责更新和每日备份。
可以花 1 美元试用 7 天。

赞助帮助项目持续运作，但不会换来对 openGym 功能的决定权：不会为赞助商保留专属功能，将来也不会。

## 支持项目

openGym 免费，并将一直免费：采用 AGPL，没有付费档位，也不会为赞助商保留专属功能。
如果它替代了你原先付费的健身记录应用，你也愿意支持项目，可以通过 Buy Me a Coffee、Ko-fi 或 GitHub Sponsors
捐助。应用中的设置 → 关于与更新也有这三个入口，iPhone 还提供前往 App Store 留下评价的快捷方式。
点一个 Star、报告问题或提交拉取请求，同样能帮助项目。

<a href="https://buymeacoffee.com/duartesantos" target="_blank">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="请我喝杯咖啡" height="60" width="217">
</a>
<a href="https://ko-fi.com/opengym" target="_blank"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="在 Ko-fi 支持 openGym" height="60"></a>

[GitHub Sponsors](https://github.com/sponsors/DuarteSantos8)

[![Star 历史图表](https://api.star-history.com/svg?repos=duartesantos8/opengym&type=Date)](https://star-history.com/#DuarteSantos8/openGym&Date)

## 许可证

**openGym 自身的代码**采用 [GNU AGPL v3.0](LICENSE) 许可证。
你可以自托管、使用、修改和分享；如果将修改后的版本作为网络服务运行，必须以相同许可证提供该版本的源代码。

> [!IMPORTANT]
> **动作媒体不受该许可证覆盖。** 静态图片和动画的版权归
> © Aliaksandr Makatserchyk、[Gym visual](https://gymvisual.com/) 所有，授权仅限用于 openGym：
> 在本仓库和自托管服务器中提供 180 px 版本，更大尺寸仅存在于应用安装包中。
> 非商业派生版本可以在保留声明的情况下原样保留这些媒体；其他用途都需要自行向 gymvisual.com 获取许可。
> `catalogue/` 中的动作文本属于 openGym，欢迎贡献。

**贡献：** 拉取请求需要一次性签署[贡献者许可协议（CLA）](CLA.md)：
你保留自己作品的版权，openGym 可以使用并重新许可这些内容，以便应用长期保留在 App Store 和 Google Play 中；
任何已经按 AGPL 发布的版本都将继续采用 AGPL。

完整的第三方声明，包括身体图的几何数据来源，见 [NOTICE.md](NOTICE.md)。

# Mitra for TerraMaster TOS 7 (`mitra-outkastm`)

**Mitra** is an open-source, self-hosted calendar and task planner that brings events and tasks together onto one unified timeline — featuring week, month, year, timeline, and table views, drag-and-drop planning, subtasks, attachments, push reminders, two-way calendar/task sync (CalDAV, Google Calendar, Apple Calendar, Notion, Todoist, TickTick, Tempo), and Model Context Protocol (MCP) AI connectors — packaged for TerraMaster OS 7 (TOS 7) NAS systems by **OutkastM**.

---

## Overview & Key Features

- **Unified Calendar & Task Timeline:** Plan events and tasks side by side in week, month, year, timeline, and table views, with a Planning backlog for undated tasks and time estimates.
- **Local-First & Sync-Ready:** Store calendars directly in Mitra's own local SQLite database with no external account required, or enable two-way sync with CalDAV, Google Calendar, Apple Calendar, Notion, Todoist, TickTick, and Tempo, plus read-only ICS feed subscriptions.
- **Modern Productivity & AI Support:** Includes availability views, subtasks and dependencies, file attachments, guest lists, push reminders, 15 languages (including RTL), light/dark themes, optional multi-user sign-in, and MCP connectors for AI assistants.

## First-Time Setup & Login

1. Open **TOS App Center** and install **Mitra** (`mitra-outkastm`).
2. Launch Mitra from the TOS 7 desktop or navigate to `http://NAS_IP:3290`.
3. **Authentication:** Out of the box, Mitra runs in single-user mode with no sign-in required. Multi-user authentication can be enabled in settings if you expose Mitra beyond your private LAN.
4. **Public HTTPS Reverse Proxy (Optional):** If accessing Mitra over a public domain via an HTTPS reverse proxy (recommended for OAuth calendar integrations and push notifications), set `MITRA_URL=https://mitra.example.com` in **TOS Docker / Container Manager**.

## Port, Storage & Permissions

- **WebUI URL:** `http://NAS_IP:3290` (Host port `3290` -> Container port `3000`, HTTP)
- **Container Image:** `ghcr.io/a11delavar/mitra:0.9.1` from **GitHub Container Registry (`ghcr.io`)** (multi-arch `linux/amd64` & `linux/arm64`)
- **Persistent Data Mount:**
  - `/data` -> `/app/data:rw` (SQLite database and attachments stored under `/Volume<N>/DockerAppData/mitra-outkastm/data`)
- **Container User:** Runs as unprivileged user `1000:1000` (`PUID=1000`, `PGID=1000`). Ensure the host `/data` directory grants read/write permissions to UID/GID `1000:1000`.

---

# Privacy Policy & Open-Source License Notice

## Part 1: Privacy Policy

### 1. Package Maintainer & Build Disclaimer
This TOS 7 Docker Compose package (`mitra-outkastm`) is assembled and maintained by **OutkastM** (`https://tmnascommunity.eu`) using the official upstream multi-arch container image `ghcr.io/a11delavar/mitra:0.9.1` published on **GitHub Container Registry (`ghcr.io`)** by **a11delavar**. The maintainer does not modify the upstream container image, does not operate any backend servers for Mitra, and does not collect, receive, or have access to any user data.

### 2. Local Data Processing
Mitra runs locally on your TerraMaster NAS. All calendars, events, tasks, subtasks, notes, attachments, and settings are stored strictly inside your local SQLite database under `/app/data` (`/Volume<N>/DockerAppData/mitra-outkastm/data`). Mitra contains no analytics or telemetry.

### 3. Third-Party APIs & Network Data Flow

| Endpoint / Interface | Direction | Purpose | Required? |
| --- | --- | --- | --- |
| `http://NAS_IP:3290` (Container port `3000`, `/api/health`, WebUI & MCP) | Local LAN Inbound | Local web interface, MCP API, and Node HTTP health checks | Required (Local only) |
| External Calendar & Task Providers (CalDAV, Google Calendar, Apple Calendar, Notion, Todoist, TickTick, Tempo, ICS feeds) | Outbound HTTPS | Two-way calendar/task sync or read-only calendar subscriptions only when explicitly connected by the user | Optional (Opt-in) |
| Browser Web Push Endpoints | Outbound HTTPS | Delivers event/task reminders if push notifications are enabled | Optional (Opt-in) |

With no external integrations connected, Mitra operates completely offline inside your local network.

### 4. Data Retention & Deletion
All SQLite database files and attachments remain solely on your NAS under `/Volume<N>/DockerAppData/mitra-outkastm/data`. You can back up or delete data at any time, or permanently erase all stored data by uninstalling the package and removing its `DockerAppData` directory.

### 5. Security Measures
- Runs strictly as unprivileged non-root user `1000:1000` (`node:26-bookworm-slim` runtime) without `privileged` mode or `host` networking.
- Uses Node's built-in HTTP probe against `http://127.0.0.1:3000/api/health` for container health monitoring.
- Zero telemetry or external analytics scripts.

## Part 2: Upstream Open-Source Software License

Mitra is free and open-source software licensed under the **GNU Affero General Public License v3.0 (`AGPL-3.0-only`)**.

- **License Text:** <https://github.com/a11delavar/mitra/blob/main/LICENSE>
- **Source Code:** <https://github.com/a11delavar/mitra>

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU Affero General Public License v3.0 for more details.

## Part 3: Contact & Support

- **Community Page & Downloads (OutkastM):** <https://tmnascommunity.eu/download/mitra-docker>
- **Upstream Website & Docs:** <https://mitracal.com/> / <https://mitracal.com/docs/>
- **Upstream Project & Issue Tracker:** <https://github.com/a11delavar/mitra>

---

# 隐私政策与开源软件许可声明（中文版）

## 第一部分：隐私政策

### 1. 打包维护者与免责声明
本 TOS 7 Docker Compose 安装包（`mitra-outkastm`）由社区维护者 **OutkastM**（`https://tmnascommunity.eu`）基于上游作者 **a11delavar** 发布于 **GitHub Container Registry（`ghcr.io`）** 的官方多架构镜像 `ghcr.io/a11delavar/mitra:0.9.1` 打包维护。维护者未修改上游容器镜像，不运营任何后台服务器，也不会收集、接收或访问您的任何数据。

### 2. 本地数据处理
Mitra 完全运行在您的铁威马 TerraMaster NAS 本地环境中。所有日历、日程事件、任务、子任务、附件及设置均保存在您本地 `/app/data`（`/Volume<N>/DockerAppData/mitra-outkastm/data`）的 SQLite 数据库中。应用不包含任何遥测或第三方统计分析。

### 3. 第三方接口与网络数据流向

| 接口 / 地址 | 方向 | 用途 | 是否必需 |
| --- | --- | --- | --- |
| `http://NAS_IP:3290`（容器端口 `3000`，`/api/health`、WebUI 与 MCP） | 局域网本地入站 | 本地网页日历界面、MCP 接口与 Node 内置健康检查 | 必需（仅本地） |
| 外部日历与任务服务（CalDAV、Google Calendar、Apple Calendar、Notion、Todoist、TickTick、Tempo、ICS 订阅） | 出站 HTTPS | 仅在用户主动绑定后进行双向同步或只读订阅 | 可选（需手动开启） |
| 浏览器 Web Push 推送服务 | 出站 HTTPS | 仅在用户启用提醒通知后发送推送 | 可选（需手动开启） |

在不绑定外部服务的情况下，Mitra 可完全离线运行于您的局域网内。

### 4. 首次使用与数据保留
- 默认单用户免登录模式，安装后访问 `http://NAS_IP:3290` 即可直接使用；如需公网访问，建议在设置中开启多用户登录并配置 HTTPS 反向代理及 `MITRA_URL` 环境变量。
- 所有数据均保存在 `/Volume<N>/DockerAppData/mitra-outkastm/data`，卸载应用并清理该目录即可彻底删除全部数据。

### 5. 安全措施
- 容器严格以非 root 用户 `1000:1000` 运行，不启用 `privileged` 特权模式，不使用 `host` 网络模式。
- 使用 Node 内置 HTTP 探针检测 `http://127.0.0.1:3000/api/health`，无任何内置遥测。

## 第二部分：上游开源软件许可

Mitra 为自由开源软件，采用 **GNU Affero 通用公共许可证 v3.0（`AGPL-3.0-only`）** 发布。

- **完整许可证文本：** <https://github.com/a11delavar/mitra/blob/main/LICENSE>
- **上游源代码仓库：** <https://github.com/a11delavar/mitra>

本程序按“原样”发布，不附带任何明示或暗示的担保，详情请参阅 GNU Affero General Public License v3.0 协议条款。

## 第三部分：联系与支持

- **社区下载与支持页面（OutkastM）：** <https://tmnascommunity.eu/download/mitra-docker>
- **上游官方网站与文档：** <https://mitracal.com/> / <https://mitracal.com/docs/>
- **上游项目与问题反馈：** <https://github.com/a11delavar/mitra>

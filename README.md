<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./logos/双生之韵/logo-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="./logos/双生之韵/logo-light.png" />
  <img src="./logos/双生之韵/banner.png" alt="Symedia Logo" width="460" />
</picture>

<h3>全能型云盘媒体自动化与 Emby 生态管家</h3>

<p>
  <a href="https://www.symedia.top"><img src="https://img.shields.io/badge/官方文档-Wiki-2ea44f?style=flat-square&logo=bookstack&logoColor=white" alt="Wiki" /></a>
  <a href="https://hub.docker.com/r/shenxianmq/symedia"><img src="https://img.shields.io/badge/Docker-shenxianmq%2Fsymedia-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" /></a>
  <img src="https://img.shields.io/badge/Architecture-Pure%20Go%20(0--CGO)-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Pure Go" />
  <img src="https://img.shields.io/badge/Platform-linux%2Famd64%20%7C%20linux%2Farm64-555555?style=flat-square&logo=linux&logoColor=white" alt="Platform" />
</p>

<p>
  集 <b>多网盘 STRM / 软链同步</b>、<b>智能归档刮削</b>、<b>权重洗版</b>、<b>影视聚合发现</b>、<b>TG 搜片追更</b>、<b>多端 Bot 控制</b> 与 <b>Emby 深度联动</b> 于一体的一站式媒体自动化中心。
</p>

</div>

---

## ✨ 核心功能亮点

### 1. 多网盘同步与 STRM 自动化
- **六大主流网盘直连**：原生支持 **115 网盘**、**123 云盘**、**阿里云盘**、**夸克网盘**、**天翼云盘**、**光鸭云盘** 及 **CloudDrive2 (gRPC 实时监听)**。
- **高效安全的目录树同步**：支持 115 目录树同步、123 目录树同步与本地挂载增量同步，支持本地软链接与本地/HTTP `.strm` 生成，兼顾大库同步效率与稳定性。
- **挂载保护与删除熔断护栏**：内置挂载健康检查与删除熔断保护，遇到掉盘、挂载异常或目录树异常时自动暂停清理，防止误删本地媒体库。

### 2. 智能识别、归档刮削与权重洗版
- **高精度命名引擎**：融合 Rebulk、GuessIt、Anitopy 与 AI 辅助识别，精准提取片名、年份、季集、分辨率、杜比视界、HDR、音轨、特效字幕等 40+ 维媒体属性。
- **多源元数据与自定义模板**：整合 **TMDB**、**豆瓣**、**Fanart.tv** 数据源，支持 Jinja2 自定义重命名与二级目录分类规则，支持 `ffprobe` 按需懒探测。
- **MetaWeight 权重洗版**：通过可视化权重滑块与规则策略（版本控制、分辨率、杜比视界、动态范围、资源类型、字幕、文件体积），自动优选高质量片源并支持多版本共存。

### 3. 影视探索发现与全自动追更
- **多源聚合发现页**：一站浏览 **TMDB**、**豆瓣**、**豆瓣榜单** 与 **豆瓣片单**，支持多维度筛选排序与沉浸式影视详情页（高清海报/剧照背景、演职员表、关联推荐与一键搜索/订阅）。
- **Telegram 搜片与追更**：内置 TG 公开频道聚合搜索与关键词自动追更，支持 **电影 / 电视剧订阅管理** 与 **可视化追更日历**，联动网盘助手一键转存入库。

### 4. 多端机器人与实时消息联动
- **原生交互式 Bot**：支持 **Telegram Bot**（富交互菜单与状态流转）、**企业微信**（加密回调与口令）、**VoceChat**、**Bark** 推送与远程指令转存。
- **5 秒聚批防刷屏通知**：归档入库、Emby 新片入库、网盘扫码与 Cookie 异常告警支持自定义通知模板，自动合并高频通知。

### 5. 37+ 内置插件与沙盒扩展中心
- **网盘工具箱**：115/123/阿里/夸克/天翼/光鸭转存助手、115 扫码登录、115/123 秒传、115 离线下载、115 快速同步元数据、115 文件/目录极速清理与定时清空回收站。
- **Emby 深度增强**：5 秒聚批局部刷新、**一键更换 Emby 媒体库封面**、**静态封面制作**（6 套模板，1920×1080 导出）、**动态封面制作**（5 套模板，Animated WebP）、Emby 多版本电影合并、缺集检查、本地剧集组、深度删除与收藏同步。
- **媒体处理与系统工具**：字幕提取、Srt2Ass 字幕转换、批量文件重命名、文本替换、空文件夹清理、RSS 代理、DockerCopilot 联动与一键自更新，并配备独立沙盒化 **扩展中心**。

---

## 🖼️ 界面预览

### 仪表盘（明暗双主题无缝切换）
> 实时展示近期入库影视轮播、CPU/内存/网络/磁盘占用、媒体库统计趋势与本周追更日历。

| 暗色主题（Dark Mode） | 浅色主题（Light Mode） |
| :---: | :---: |
| <img src="./docs/screenshots/dashboard-dark.png" alt="暗色主题仪表盘" /> | <img src="./docs/screenshots/dashboard-light.png" alt="浅色主题仪表盘" /> |

### 探索发现 & 沉浸式影视详情
> 聚合 TMDB 与豆瓣片单榜单，支持海量片源筛选；点击影片进入全幅沉浸式详情页，查看演职员、相似推荐并一键发起搜索或订阅。

| 探索发现海报墙 | 沉浸式影视详情页 |
| :---: | :---: |
| <img src="./docs/screenshots/discover.png" alt="探索发现" /> | <img src="./docs/screenshots/media-detail.png" alt="影视详情页" /> |

### TG 聚合搜片 & 链接同步中心
> 一键检索多个 Telegram 资源频道并直接触发转存/订阅；多挂载源 STRM 与软链接任务集中调度、状态一目了然。

| Telegram 资源聚合搜索 | 多网盘链接同步任务 |
| :---: | :---: |
| <img src="./docs/screenshots/tg-search.png" alt="TG 资源搜索" /> | <img src="./docs/screenshots/sync-list.png" alt="链接同步" /> |

### 智能权重洗版 & 37+ 插件生态矩阵
> 可视化调节画质、HDR/杜比视界、字幕与体积权重，精准控制洗版策略；内置丰富网盘、Emby、封面与文件管理插件开箱即用。

| MetaWeight 权重洗版 | 内置插件中心 |
| :---: | :---: |
| <img src="./docs/screenshots/meta-weight.png" alt="权重洗版" /> | <img src="./docs/screenshots/plugins.png" alt="插件中心" /> |

---

## 🚀 快速部署（Docker Compose）

使用官方双架构镜像 `shenxianmq/symedia`（`linux/amd64` / `linux/arm64`；正式通道 `latest`，测试尝鲜通道 `beta`，具体版本通道以官方公告为准）。新安装需准备有效激活码 `LICENSE_KEY` 并映射宿主机 Docker 套接字（只读）：

```yaml
services:
  symedia:
    image: shenxianmq/symedia:latest
    container_name: symedia
    restart: always
    network_mode: host
    environment:
      - TZ=Asia/Shanghai
      - LICENSE_KEY=<你的激活码>
      - NO_PROXY=localhost,127.0.0.1,::1,172.17.0.1
      - SA_2FA=false
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./config:/app/config
      - ./CloudNAS:/CloudNAS:rslave   # 飞牛 fnOS 请改为 :rshared
      - ./media:/media
```

> 提示：使用 `network_mode: host` 时无需配置 `ports`，服务默认监听 `8095` 端口；切勿将配置目录挂载到旧路径，现行容器统一持久化到 `/app/config`。

启动后访问 `http://<你的设备IP>:8095` 即可进入 Web 管理界面。更多详细配置与插件教程请查阅官方网站与文档：

- 🌐 **官方网站**：[https://www.symedia.top](https://www.symedia.top)
- 📚 **官方 Wiki**：[https://wiki.symedia.top](https://wiki.symedia.top)

---

## 💖 支持项目

**如果你觉得这个项目对你有帮助，可以考虑赞助我。你的支持将有助于这个项目的持续发展和改进 🙏**

<p align="center"><img src="https://raw.githubusercontent.com/BMCBL/.github/main/profile/logo.png" alt="BMCBL logo" width="240"></p>

<h1 align="center">BMCBL</h1>

<p align="center">Better Minecraft Bedrock Launcher<br>使用 Rust 与 GPUI 构建的 Minecraft 基岩版启动器。</p>

## 功能

- **启动与版本**：在 Windows 上启动 UWP / GDK 正式版、预览版和教育版；搜索、筛选版本，识别本地包、重新下载并检查完整性。
- **资源与存档**：浏览、筛选和安装 CurseForge 基岩版资源；管理 Mod、资源包、行为包、地图、截图和服务器。
- **皮肤**：管理皮肤包，预览普通、4D 与自定义几何皮肤，适配 UWP / GDK 版本。
- **地图编辑**（测试阶段）：提供 2D / 3D 编辑、版本匹配的方块搜索、模型与图片导入、地图画、区块与记录编辑，以及撤销 / 重做。
- **账号**：支持多个 BMCBL 托管账号的登录、保存、切换和重新验证，覆盖 Windows、Linux 与 macOS；Windows 还支持系统 Xbox 账号。Android 的多账户功能尚未实现。
- **备份与云存档**：管理本地地图增量快照和存档副本，支持校验、导出与跨账号导入；Windows GDK 自定义云存档代理处于测试阶段，支持 HTTPS WebDAV、S3 兼容服务和同步文件夹。

## 插件与相关项目

BMCBL 支持 WASM 沙箱插件，可通过页面与窗口注入、权限和任务机制扩展启动器功能。相关项目包括：

- [PaperConnect](https://github.com/BMCBL/PaperConnect)：创建和分享基岩版联机房间，好友可通过联机码加入。
- [WorldPort](https://github.com/BMCBL/WorldPort)：在基岩版与 Java 版之间双向转换世界存档。

## 平台

**Windows 10 / 11** 是主要支持平台；**Linux** 的 GDK 启动已基本完成，可通过 Proton / Wine 运行，在线能力仍需完善；**macOS** 的游戏启动仍在规划中；**Android** 也在计划中，但后续维护可能性不高。

## 了解更多

[项目仓库](https://github.com/Chlna6666/Better-Minecraft-Bedrock-Launcher) · [下载与发行版](https://github.com/Chlna6666/Better-Minecraft-Bedrock-Launcher/releases)

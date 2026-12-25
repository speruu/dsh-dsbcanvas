# DSH 无限画布（dsh-dsbcanvas）

DSH 桌面版的无限画布插件。它和 [DS Bot 版无限画布](https://github.com/speruu/dsb-canvas) 是同一套代码、同一个插件 ID `dsb-canvas`：在同一张画布上整理参考图、裁切、批量排版，用节点工作流把文案、图片、视频生成串起来，支持多渠道模型配置和项目导入导出。

**当前源码版本 1.1.2**（公开 Release 另行发布）。画布底部每次提交独立确认，受理后可换文案或参考再提交；渠道按既有并发上限运行或排队，本地订阅串行排队；中断先核对再续，避免重复。4K 图片请求的等待上限为 3 至 5 分钟；遇到 502 先核对账单与运行记录，不自动重发。最近可用的安装包仍是 [v1.0.0-alpha.1](https://github.com/speruu/dsh-dsbcanvas/releases/tag/v1.0.0-alpha.1)（`dsb-canvas-1.0.0-alpha.1.tgz`）。

> 1.0.0-alpha.1 是预览版：DSH 宿主兼容、双向项目迁移和面板插槽在隔离环境验证通过，**尚未在真实 DSH 客户端安装验收**，真实渠道出图、订阅和计费也未验证。1.1.1 公开发布前，下面的安装步骤按 1.0.0-alpha.1 包操作。

## 1.1.0 新增

- **创作起点**：按电商商品、海报主图、社媒内容、视频动效、详情长图分组的多路模板。选中后只在本机生成草稿，不调用生成服务、不写项目文件，落图由外层确认。
- **简报与统一风格**：一份简报配一组预设风格，所选模板共用同一份文案与风格，避免逐张重写。
- **查找节点并追溯上游**：按名称和类型定位节点，顺着连线回溯它的上游来源，改图前先看清是谁给的输入。
- **本机网页预览**：多一个不装插件的入口——把画布打成离线包，在本机浏览器打开同一套画布，不联网、不扫本机 CLI、未配渠道只能模拟；仅回环可用，不随插件发布。

## 安装到 DSH

1. 在本仓库打包：`npm ci` 后执行 `npm run pack:hosts`，DSH 包落在 `dist/dsh-artifacts/`；或直接用已发布的 `dsb-canvas-1.0.0-alpha.1.tgz`。
2. 打开 DSH 的插件管理，选择本地插件包，填 tgz 的完整路径，安装并启用。当前版本不接受本地包或提示缺依赖就停下，不要手动覆盖客户端文件。
3. 侧栏出现「设计模式」入口，点开就是画布。

**两个宿主分别打包、分别安装**：本仓库只产出 DSH 包；DS Bot 包在 [dsb-canvas](https://github.com/speruu/dsb-canvas) 专属树里构建，不要在根目录用同一个包同时装两个宿主。装错通常表现为没有面板或清单校验失败。

## 数据放哪

- DSH：`$DSH_HOME/data/dsb-canvas/`，没设 `DSH_HOME` 时是 `~/.dsh/data/dsb-canvas/`
- 画布接口走 DSH 宿主的连接服务，沿用宿主权限，不另开端口
- 不填渠道、不登录订阅也能用本地编辑、保存、导出；真出片要自己配渠道

## 本机网页预览

1.1.0 的第三个入口：不装任何宿主插件，也能在本机浏览器里打开同一套画布。

```sh
node scripts/build-web-preview.mjs   # 产出 dist/web-preview/
node dist/web-preview/start.mjs      # 启动预览
```

只监听回环，端口由系统分配，启动日志给出实际地址；`/` 会跳到 `/?home=1`，直接进创作起点视图。数据目录放在 `dist` 之外（Windows 为 `%LOCALAPPDATA%\dsb-canvas-web-preview\`），与 DS Bot、DSH 的宿主目录互不相干。完全离线：不联网、不扫描本机 CLI、不调用真实渠道，未配置渠道时只能模拟。它是独立入口，不是宿主安装包，也不进插件包。

## 开发与测试

- 源码在 `stage-1/`（画布、工作流、创作起点、生成适配器），宿主入口在 `plugin/`
- `npm run test:hosts`：宿主兼容测试，默认走隔离的客户端模块表；把 `DSH_MODULES_SRC` 指向官方源码的 `packages/client/modules/src` 绝对目录可换用官方模块加载器
- `npm test`：画布与工作流用例；浏览器用例需要本机 Chrome
- `node scripts/check-privacy.mjs`：提交前隐私扫描
- 说明见 [docs/dsh.md](docs/dsh.md)、[docs/phase-b.md](docs/phase-b.md)

测试和安装验收写明跑过什么、没跑什么；没有记录的项目不要当成已验证。

## 许可

MIT

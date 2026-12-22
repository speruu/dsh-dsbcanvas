# DSH 无限画布（dsh-dsbcanvas）

DeepSeek Harness（DSH）桌面版的无限画布插件。它和 [DS Bot 版无限画布](https://github.com/speruu/dsb-canvas) 是同一套代码、同一个插件 ID `dsb-canvas`：在同一张画布上整理参考图、裁切、批量排版，用节点工作流把文案、图片、视频生成串起来，支持多渠道模型配置和项目导入导出。

**下载安装包**：[v1.0.0-alpha.1](https://github.com/speruu/dsh-dsbcanvas/releases/tag/v1.0.0-alpha.1)（`dsb-canvas-1.0.0-alpha.1.tgz`）

> 1.0.0-alpha.1 是预览版：DSH 宿主兼容、双向项目迁移和面板插槽在隔离环境验证通过，**尚未在真实 DSH 客户端安装验收**，真实渠道出图、订阅和计费也未验证。先当预览用，别拿它做付费任务。

## 安装到 DSH

1. 下载 Release 里的 `dsb-canvas-1.0.0-alpha.1.tgz`，保持压缩包原样。安装前先备份项目。
2. 打开 DSH 的插件管理，选择本地插件包，填这个 tgz 的完整路径，安装并启用。当前版本不接受本地包或提示缺依赖就停下，不要手动覆盖客户端文件。
3. 侧栏出现「设计模式」入口，点开就是画布。

**一个宿主只能装对应包**：DSH 装这个仓库的包，DS Bot 装 [dsb-canvas](https://github.com/speruu/dsb-canvas) 的包。装错通常表现为没有面板或清单校验失败。

## 数据放哪

- DSH：`$DSH_HOME/data/dsb-canvas/`，没设 `DSH_HOME` 时是 `~/.dsh/data/dsb-canvas/`
- 画布接口走 DSH 宿主的连接服务，沿用宿主权限，不另开端口
- 不填渠道、不登录订阅也能用本地编辑、保存、导出；真出片要自己配渠道

## 开发

- 源码在 `stage-1/`（画布、工作流、生成适配器），宿主入口在 `plugin/`
- `npm run test:hosts`：宿主兼容测试；`node scripts/check-privacy.mjs`：隐私扫描
- 说明见 [docs/dsh.md](docs/dsh.md)、[docs/phase-b.md](docs/phase-b.md)

## 许可

MIT

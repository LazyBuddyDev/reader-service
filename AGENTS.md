# 阅读服务维护指南

Windows x64 独立阅读服务，管理本地导入、在线来源、本应用书架、正文和阅读位置。MIT 主服务通过私有 stdin/stdout 调用独立 GPL-3.0-only 正文辅助程序。

[实现入口](README.md#实现入口) · [业务 API](docs/module-api.md) · [构建与打包](README.md)。源码、文档、开发方案和构建产物按[统一文件放置规范](https://github.com/LazyBuddyDev/LazyBuddy/blob/main/docs/file-layout.md)归位。

- 按[数据契约](docs/module-api.md#数据归属与标识)区分书籍 ID、来源和内容版本，保护导入原文件及现存书架与位置。
- 在线来源遵循[接入与验收规范](docs/module-api.md#来源接入与验收规范)。辅助程序的协议实现和许可见[辅助程序说明](helpers/fanqie/README.md)。
- 完整模块包经 [package.ps1](scripts/package.ps1) 生成，随包交付辅助程序的对应源码与许可。隔离测试显式设置服务数据根目录。

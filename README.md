# Reader service

Windows x64独立本地阅读服务，无需额外安装Python或Lua环境，独立正文辅助程序内嵌LuaJIT。主服务采用MIT许可；独立正文辅助程序采用GPL-3.0-only，随模块提供其许可及对应源码。

开发或修改在线来源前，遵循[来源接入与验收规范](docs/module-api.md#来源接入与验收规范)，分别验证网页、App等实际接入端的免费范围与章节权限。

支持TXT和无DRM可重排EPUB的导入、书库、目录、分块正文、章内检索、图片、阅读偏好与进度。书籍ID、来源标识和内容版本分离；客户端使用章节/正文块/Unicode字符偏移定位，不依赖屏幕像素。另提供番茄App公开搜索、官网目录和App按需正文，以及七猫App、米读App和书旗App免费库的搜索、完整目录及正文。接入端分别验证，不用网页VIP标记推断App付费；七猫仅显示已验证普通文本阅读类型，不使用网页试读或推荐正文。在线书籍可直接阅读或加入本应用书架，正文只在有界内存中保留最近3章。书旗按App自身权限过滤VIP/未知类型，只接入免费作品范围；旧网页试读书架记录保留，不自动改成App来源。追更、跨来源聚合/换源、账号和同步尚未接入。

本地导入正文保留标题、段落、基础粗体/斜体及图片。复杂CSS、字体、音视频、固定版式、DRM、交互脚本和EPUB任意布局不在当前支持范围；超长段落拆块后只保留文本。书内片段链接保留为内容信息，当前客户端不提供脚注跳转。

```powershell
cargo test --locked
cargo test --manifest-path helpers/fanqie/Cargo.toml --locked
powershell -NoProfile -File scripts/package.ps1 -Destination <绝对包暂存根目录>
```

打包输出`<暂存根目录>/reader/0.1.18/`完整包及`target/packages/reader-0.1.18.zip`，包含精确依赖对应的许可文件。已存在的不可变包不覆盖，准备失败的`.pending`目录需核对后清理。测试临时数据在`tmp/`；源码不应作为构建缓存删除。

启动前必须设置独立持久目录`LAZYBUDDY_DATA_DIR`，API见[模块API](docs/module-api.md)。协议使用私有stdin/stdout，每行一个JSON；服务不输出日志；只有显式搜索、打开在线详情或准备章节时请求相应的固定官方HTTPS端点。宿主拥有服务进程树与生命周期。

## 实现入口

| 职责 | 入口 |
| --- | --- |
| JSON Lines、业务派发和书库 | [main.rs](src/main.rs)、[lib.rs](src/lib.rs)、[model.rs](src/model.rs) |
| 导入、解析和任务取消 | [parse.rs](src/parse.rs)、[job.rs](src/job.rs) |
| 在线搜索、目录和正文 | [online.rs](src/online.rs)、[body.rs](src/body.rs)、[midu.rs](src/midu.rs) |
| App 辅助程序与许可 | [main.rs](helpers/fanqie/src/main.rs)、[README.md](helpers/fanqie/README.md)、[README.md](licenses/README.md) |
| 定向验证与打包 | [reader.rs](tests/reader.rs)、[module.json](module.json)、[package.ps1](scripts/package.ps1) |

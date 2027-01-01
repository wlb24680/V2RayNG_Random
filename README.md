# v2rayNG arm64 自定义包名版

用 GitHub Actions 编译 [2dust/v2rayNG](https://github.com/2dust/v2rayNG) 的 arm64 APK，并替换应用包名、名称和图标。本仓库不保存上游源码，工作流在编译时拉取并修改。

本项目为非官方版本，与上游作者无关。

## 版本信息

| 项目 | 值 |
|---|---|
| 上游版本 | 2.4.10（提交 `e20a08af`） |
| 默认包名 | `com.fppedqq.xzsnsbkt` |
| 默认应用名 | `NetLink` |
| 架构 | arm64-v8a |
| 目标系统 | Android 17（API 37） |
| 最低系统 | Android 7.0（API 24） |

## 编译

1. 打开仓库的 **Actions** 页面。
2. 选择 **Build arm64 APK (custom package)**。
3. 点 **Run workflow**，按需填写：
   - **applicationId**：包名（小写字母、数字、下划线，用点分隔）
   - **App name**：应用名称，最多 30 个字符，不能含 `< > & ' " \ / : * ? | @ %`
   - **Publish a GitHub Release**：勾选后编译完成自动发布
4. 运行成功后，在该次运行页面底部下载 `arm64-v8a-apk` 并解压。

更换包名后，系统会把它当作另一个应用，原有配置不会自动带过去。

## 图标

在仓库根目录放置以下文件：

| 文件 | 用途 | 要求 |
|---|---|---|
| `icon.png` | 桌面图标、应用内图标、TV 横幅 | 正方形 PNG，建议 1024×1024。没有此文件则保留原图标 |
| `stat_icon.png`（可选） | 通知栏和快捷开关图标 | 透明背景上的纯白图形，建议 256×256 |

不透明的图片会以左上角像素的颜色作为图标背景色；透明背景的图片使用白色背景。

## Cloudflare IP 优选

用于套了 Cloudflare CDN 的节点（WS、HTTPUpgrade、XHTTP、gRPC、H2 传输，且带有域名）。REALITY 和基于 UDP 的协议不支持。

1. 在主界面选中节点，并断开连接。
2. 打开侧边菜单 → **Cloudflare IP 优选** → **开始优选**。
3. 在结果里点 **使用**，会另存一个新节点（地址换成优选 IP，SNI 和 Host 保留原域名）并选中它，原节点不变。
4. 重新连接。

流程：从 Cloudflare 公布的 IPv4 段抽取 200 个地址测 TCP 延迟；取前 40 个用节点域名请求 `/cdn-cgi/trace` 验证；最后对 5 个依次测下载速度（每个最多 3 MB）。

说明：

- 结果只代表测速时的网络环境，换网络或一段时间后建议重新优选。
- 下载速度测的是该 IP 到 Cloudflare 测速服务的速度，不包含节点源站，实际速度可能不同。
- 新节点放在默认分组，订阅更新不会删除它，但订阅里的节点参数变化也不会同步过来。
- 暂不支持 IPv6。

## 签名

在仓库 **Settings → Secrets and variables → Actions** 中添加：

| 名称 | 内容 |
|---|---|
| `KEYSTORE_BASE64` | PKCS12 密钥库的 Base64 编码（单行） |
| `KEYSTORE_PASSWORD` | 密钥库密码 |

密钥别名必须是 `app`。

未设置时，工作流会生成一次性密钥，之后编译的版本无法覆盖安装，需要先卸载（卸载前请在应用内备份配置）。

**密钥和密码不要提交到仓库，也不要放进 Release。**

## 对上游源码的改动

| 文件（位于 `V2rayNG/app/` 下） | 改动 | 原因 |
|---|---|---|
| `build.gradle.kts` | 替换 `applicationId` | 更换包名 |
| `src/main/res/xml/shortcuts.xml` | 替换 4 处 `targetPackage` | 保证桌面快捷方式可用 |
| `src/main/java/com/v2ray/ang/util/Utils.kt` | `isXray()` 固定返回 `true` | 原逻辑按包名前缀判断内核类型，改名后会误判 |
| `src/main/res/values*/strings.xml` | 替换 `v2rayNG` 字样 | 修改应用名称 |
| `src/main/res/mipmap-*` 及背景色 | 由 `icon.png` 生成；移除单色图层 | 修改图标 |

`namespace` 保持 `com.v2ray.ang`，Java/Kotlin 类名和 native 库绑定不变。

功能代码在仓库根目录的 `cf-optimize.patch` 中，新增了优选逻辑、界面、中英文字符串和单元测试，并修改了菜单和 `AndroidManifest.xml`。

## 已知限制

- 应用内"检查更新"指向官方安装包，安装后是另一个应用。请通过本仓库更新。
- `v2rayng://` 链接与官方版相同，两者同时安装时可能需要选择打开方式。
- 订阅请求的 User-Agent、日志文件名和"关于"页面中的项目链接仍指向 v2rayNG。

## 升级上游版本

1. 修改 `.github/workflows/build-arm64.yml` 中的 `ref`，以及文件里的版本号文字。
2. 如果新版本要求不同的 NDK、SDK 或构建命令，对照上游的 `.github/workflows/build.yml` 调整。
3. 重新运行工作流。若 `git apply` 失败，说明上游改动了补丁涉及的文件，需要重新生成补丁。若改包脚本报 `expected ... found ...`，说明上游相关代码已变化，需要更新脚本。

## 许可证

v2rayNG 采用 [GPL-3.0](https://github.com/2dust/v2rayNG/blob/master/LICENSE) 许可证。分发编译出的 APK 时，请遵守该许可证，并注明上游来源和所做的改动。

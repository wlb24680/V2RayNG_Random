# v2rayNG arm64 自定义包名版

用 GitHub Actions 编译 [2dust/v2rayNG](https://github.com/2dust/v2rayNG) 的 arm64 APK，并替换应用包名。本仓库不保存上游源码，工作流在编译时拉取并修改。

本项目为非官方版本，与上游作者无关。

## 版本信息

| 项目 | 值 |
|---|---|
| 上游版本 | 2.4.10（提交 `e20a08af`） |
| 默认包名 | `com.fppedqq.xzsnsbkt` |
| 架构 | arm64-v8a |
| 目标系统 | Android 17（API 37） |
| 最低系统 | Android 7.0（API 24） |

## 编译

1. 打开仓库的 **Actions** 页面。
2. 选择 **Build arm64 APK (custom package)**。
3. 点 **Run workflow**。包名可以使用默认值，也可以自行填写（小写字母、数字、下划线，用点分隔）。
4. 运行成功后，在该次运行页面底部下载 `arm64-v8a-apk` 并解压。

更换包名后，系统会把它当作另一个应用，原有配置不会自动带过去。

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

`namespace` 保持 `com.v2ray.ang`，Java/Kotlin 类名和 native 库绑定不变。

## 已知限制

- 应用内"检查更新"指向官方安装包，安装后是另一个应用。请通过本仓库更新。
- 应用名称、图标和 `v2rayng://` 链接与官方版相同，两者同时安装时可能需要选择打开方式。

## 升级上游版本

1. 修改 `.github/workflows/build-arm64.yml` 中的 `ref`，以及文件里的版本号文字。
2. 如果新版本要求不同的 NDK、SDK 或构建命令，对照上游的 `.github/workflows/build.yml` 调整。
3. 重新运行工作流。若改包脚本报 `expected ... found ...`，说明上游相关代码已变化，需要更新脚本。

## 许可证

v2rayNG 采用 [GPL-3.0](https://github.com/2dust/v2rayNG/blob/master/LICENSE) 许可证。分发编译出的 APK 时，请遵守该许可证，并注明上游来源和所做的改动。

# 逐字 · 更新源

App 内「检查更新」读取本仓库的 `version.json`：

```
https://raw.githubusercontent.com/riceFun/quickman-release/main/version.json
```

字段说明：

| 字段 | 说明 |
|---|---|
| `version` | 最新版本号（semver，和 pubspec 的 `version` 前半段一致） |
| `build` | 构建号（pubspec 的 `+` 后面） |
| `url` | 发布页地址（打开浏览器看更新说明） |
| `apk` | 直接下载地址（GitHub Release 资产） |
| `notes` | 更新说明 |
| `publishedAt` | 发布时间 |

发新版流程：构建 APK → 在本仓库发 Release（tag `vX.Y.Z`，附 `app-release.apk`）→ 更新 `version.json`。

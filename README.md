# 星河记账 · 安卓原生版

暖奶油色的个人记账 App，Kotlin + Jetpack Compose (Material3) 原生实现。

- 五个主 Tab：主页、明细、统计、记一笔、我的
- 多账本（总账本 + 最多 5 个子账本，自动汇总）
- 预算、花销日历、记账提醒（本地通知）、热更新补丁
- 账单只存在本机，覆盖安装不丢数据

## 目录

| 路径 | 说明 |
| --- | --- |
| `app/` | 安卓应用源码（Compose UI、数据层、Tinker 热更新） |
| `docs/` | GitHub Pages 官网与更新清单 `version.json` |
| `.github/workflows/` | 提交打标签后自动编译并发布 APK |

## 本地构建

```bash
# JDK 17 + Android SDK 34
gradle :app:assembleDebug
```

产物：`app/build/outputs/apk/debug/app-debug.apk`

## 更新通道

App 启动时读取 `docs/version.json`（即 Pages 上的同一份清单），`versionCode` 比本机大就提示更新。
热更新补丁走同一份清单旁的 `patch.json`，只在新基线上挂单层补丁。

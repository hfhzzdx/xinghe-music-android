# 星河音乐 · Android 客户端

参考落雪音乐（LX Music）架构与界面的安卓音乐客户端。**安装即用：不需要任何代理地址、不需要电脑或服务器**——搜索、音乐馆、排行榜、打开列表、播放、滚动歌词、收藏、历史、自定义音源、下载到本地全部在手机内完成。

> 桌面端（Windows amd64）与全量源码见主仓库：<https://github.com/hfhzzdx/xinghe-music>

## 下载安装

前往 **Releases** 下载已签名 APK：

| 文件 | 说明 |
|---|---|
| `XingheMusic-2.4.2-android-arm64.apk` | **推荐**，arm64-v8a（骁龙 8 / 现代安卓手机通用） |
| `XingheMusic-2.4.2-android-universal.apk` | 通用兜底包（含全部 ABI） |

把 APK 传到手机 → 允许「安装未知来源应用」→ 安装 → 打开即用。

- 每次构建使用相同的发布签名（keystore 存在 GitHub Secrets），可直接覆盖升级。
- 已开启明文流量 / 混合内容允许，http 音频直链可直接播放。

## 功能

- **音乐馆**：最热（按播放次数倒序）/ 最新（按发布时间倒序）列表广场 + 分类筛选 + 三列卡片墙
- **搜索**：网易云 / 酷我**聚合搜索**（同时搜索并合并去重，显示为「聚合大全」），输入即搜；支持**歌曲**与**列表**两种结果（顶部切换），自动过滤 KTV/翻唱/试听等翻录结果；**歌曲行单击即播放**
- **列表**：音乐馆「打开列表」粘贴网易云 / QQ / 汽水 / 喜马拉雅分享链接（支持 `163cn.tv` 短链、QQ 新版 `i2.y.qq.com` 与 `y.qq.com/n/ryqq_v2/playlist/` 链接、汽水 `qishui.douyin.com/s/` 分享链接）
- **稳定播放**：播放中网络断线、卡顿或直链失效时自动**换源**并从原进度续播（最多换源 3 次，仍失败自动切下一首），不再从头重播
- **歌词译文**：设置 → 播放设置 → 「外语歌词显示中文译文」，开启后外语歌同时显示原文 + 中文译文，关闭只显示原文
- **车载蓝牙歌词**：设置 → 播放设置 → 「连接汽车车机时在车机屏显示当前歌词」；通过原生 MediaSession 将当前歌词推送到蓝牙车机标题栏，并支持车机/蓝牙按键上一曲、下一曲、播放、暂停
- **排行榜**：官方榜单列表 + 曲目
- **播放**：FLAC/320K/128K 音质降级、多源兜底；全屏播放页 + 滚动歌词同步高亮 + 点击歌词跳转
- **下载到本地（v2.2 新增）**：
  - 默认保存到 `内部存储/Download/星河音乐`（Android 10+ 走 MediaStore，无需存储权限）
  - 「下载管理 → 选择目录」调用系统 SAF 文件夹选择器，可保存到任意目录（持久授权），并支持「恢复默认」
  - 原生下载插件（`XingheDownloadPlugin`）直接写入文件，不走浏览器下载；直链过期自动刷新重试；支持列表「全部下载」
- **自定义音源**：在线 URL / 离线 JS 文件导入（落雪协议），导入后在手机内沙箱运行并参与播放链接解析
- **收藏 / 历史 / 试听列表**：本地持久化
- **主题 + 背景图**：6 套主题、自定义背景图片
- **界面适配**：手机全屏列表弹层、紧凑头部、三列歌曲表（歌名/艺术家/操作）、精简底部播放器

## 技术架构

```
Web 前端（Vue 3，无构建步骤）  web/
        │ 直接函数调用
内嵌解析引擎  web/embedded-api.js   （与桌面端 server 协议一致）
        │ window.fetch → CapacitorHttp 原生 HTTP（绕过 WebView 跨域）
Android WebView（Capacitor 6）
        ├─ 原生下载插件  android-plugins/XingheDownloadPlugin.java
        └─ 构建脚本  scripts/patch_android.py（arm64 splits / 明文网络 / 插件注册 / 签名）
```

## 构建

由 GitHub Actions 自动构建（`.github/workflows/build-android.yml`）：

1. Actions → 「构建安卓 APK (已签名 Release)」→ Run workflow
2. 构建完成后自动上传产物并发布到本仓库 **Releases**（tag 为 `v<版本号>`）

需要的 Secrets：`ANDROID_KEYSTORE_BASE64`、`ANDROID_KEYSTORE_PASSWORD`、`ANDROID_KEY_ALIAS`、`ANDROID_KEY_PASSWORD`。

本地构建（需 Node 22 + JDK 17 + Android SDK）：

```bash
npm install --no-save --ignore-scripts @capacitor/core@6 @capacitor/cli@6 @capacitor/android@6
npx cap add android
npx cap sync android
# 把 release.keystore 放到 android/app/ 并设置环境变量 XINGHE_KEYSTORE_PATH / PASSWORD / KEY_ALIAS / KEY_PASSWORD
cd android && python3 ../scripts/patch_android.py && ./gradlew assembleRelease
```

## 目录结构

```
xinghe-music-android/
├── web/                          # 前端（Vue3 单页）+ 内嵌解析引擎 embedded-api.js
├── android-plugins/
│   ├── XingheDownloadPlugin.java # 原生下载插件：SAF 选目录 / MediaStore / 直接下载写入
│   └── XingheMediaPlugin.java    # 原生媒体会话插件：蓝牙/车机歌名、歌词推送、媒体按键
├── scripts/patch_android.py      # Capacitor 工程补丁（splits/明文/插件/签名）
├── capacitor.config.json
├── package.json
└── .github/workflows/build-android.yml
```

## 安装说明

- 安装包已使用 Release 密钥签名，不会提示“未签名/签名不一致”。
- 部分小米（澎湃 OS）/ OPPO / vivo / 荣耀 机型会弹出「未验证应用提醒 / 开发者身份未验证」：这是 2026 年 10 月起四家厂商对**侧载应用**（非应用商店下载）上线的 ADV 开发者实名校验，核对的是“开发者是否实名 + 包名 + 签名是否在平台登记”，与本安装包是否安全无关。本应用从 GitHub Releases 直接分发、未在小开发平台登记，因此必然显示“未验证”。点击 **仍然安装** 即可正常使用（只提醒、不拦截）。若想彻底消除提示，需开发者到小米澎湃OS开发者平台完成开发者实名 + 应用验证。

## 免责声明

仅供个人学习研究，请尊重音乐版权、支持正版。

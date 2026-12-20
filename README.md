# 私人观影 · 阅读清单（Android APK 自动编译项目包）

本项目包含完整的离线网页、配套应用图标、Capacitor 配置以及 GitHub Actions 自动编译工作流。**不需要在电脑安装 Android Studio**，上传到 GitHub 后即可自动生成可安装的 `.apk` 文件。

## 上传与下载 APK 步骤

1. **新建 GitHub 仓库**
   - 登录 [GitHub](https://github.com/)，点击右上角 `+` → **New repository**。
   - 仓库名随意填（例如 `media-reading-list-app`），选择 Public 或 Private 都可以，点击 **Create repository**。

2. **上传全部文件（注意保留隐藏目录 `.github`）**
   - 将本压缩包解压到电脑文件夹。
   - **方法 A（推荐，支持 `.github` 文件夹）**：使用 Git 命令或 GitHub Desktop 推送整个目录。
     ```bash
     git init
     git add .
     git commit -m "init android app"
     git branch -M main
     git remote add origin https://github.com/你的用户名/仓库名.git
     git push -u origin main
     ```
   - **方法 B（网页上传）**：如果用 GitHub 网页版 **Upload files**，请确认隐藏文件夹 `.github/workflows/build-apk.yml` 也一并上传了（可以在仓库的 **Actions** 页面看到工作流）。

3. **等待自动编译**
   - 上传完成后，点击仓库顶部的 **Actions** 标签页。
   - 会看到正在运行的 **Build Android APK** 任务（首次编译大约需要 **3–5 分钟**）。
   - 如果没有自动触发，点击左侧 **Build Android APK** → 右侧 **Run workflow** 手动启动。

4. **下载并安装到手机**
   - 任务变成绿色对勾（✓）后，点击该条运行记录。
   - 拉到页面底部 **Artifacts** 区域，点击 **`media-reading-list-apk`** 下载压缩包。
   - 解压后得到 `app-debug.apk`，传到 Android 手机上点击安装即可（若提示「未知来源应用」，允许安装即可）。

## 目录说明
- `www/` — 100% 离线版网页与图标（无外部 CDN 依赖）
- `android-res/` — 预生成的 Android 桌面图标（mdpi ~ xxxhdpi）
- `capacitor.config.json` — App 名称、包名与主题背景色配置
- `.github/workflows/build-apk.yml` — GitHub Actions 自动编译脚本

## 使用提示
- 所有清单内容、勾选状态和个人笔记均保存在手机本地存储中，完全离线可用。
- 若未来卸载重装 APK，请先通过右上角 `⋮` 菜单 → **导出备份 (JSON)** 保存记录（部分 Android WebView 环境下若导出/导入无响应，可作为常规注意事项知悉）。

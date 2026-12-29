# 体素弹弹消 - 安卓 APK 打包说明

本工程已经把游戏完整离线资源放进了 `app/src/main/assets/www/index.html`，无需联网即可在手机运行。

## 方法一：GitHub Actions 云端一键打包（推荐，电脑不用装 Android Studio）
1. 在 GitHub 新建一个仓库（Public 或 Private 都可以）。
2. 把本压缩包解压后的所有文件（**注意保留隐藏文件夹 `.github/workflows/build-apk.yml`**）上传到仓库根目录。
3. 打开仓库的 **Actions** 页面，等待约 2 分钟构建完成。
4. 点击最新一次构建任务，在底部的 **Artifacts** 下载 `VoxelFlow-Debug-APK`，解压后就是可直接安装到安卓手机的 `app-debug.apk`！

## 方法二：使用 Android Studio 本地打包
1. 下载安装 [Android Studio](https://developer.android.com/studio)。
2. 打开本工程目录 `VoxelFlowAndroid`。
3. 等待 Gradle 同步完成后，点击顶部菜单：`Build -> Build Bundle(s) / APK(s) -> Build APK(s)`。
4. 生成的 APK 位于 `app/build/outputs/apk/debug/app-debug.apk`。

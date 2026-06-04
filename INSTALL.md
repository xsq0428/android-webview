# WebViewApp 安装指南

## 项目已成功搭建！

### 构建信息
- **APK 位置**: `WebViewApp/app/build/outputs/apk/debug/app-debug.apk`
- **文件大小**: 5.6 MB
- **应用 ID**: `com.example.webviewapp`
- **版本**: 1.0

### 项目结构

```
/workspace/
├── website/
│   └── index.html          # 示例网站源码
└── WebViewApp/             # Android 项目
    ├── app/
    │   ├── src/main/
    │   │   ├── java/.../MainActivity.kt
    │   │   ├── res/        # 资源文件
    │   │   └── AndroidManifest.xml
    │   └── build.gradle.kts
    ├── gradle/
    ├── build.gradle.kts
    └── README.md
```

## 使用说明

### 1. 修改网站地址

编辑 `WebViewApp/app/src/main/java/com/example/webviewapp/MainActivity.kt`:

```kotlin
companion object {
    private const val WEBSITE_URL = "https://your-website.com" // 改为你的网站
}
```

### 2. 修改应用名称

编辑 `WebViewApp/app/src/main/res/values/strings.xml`:

```xml
<string name="app_name">你的应用名称</string>
```

### 3. 使用示例网站

将 `website/index.html` 部署到您的服务器后，更新 `WEBSITE_URL` 即可。

## 安装 APK

### 方式 1: 通过 ADB 安装

```bash
export ANDROID_HOME=/opt/android-sdk
$ANDROID_HOME/platform-tools/adb install -r /workspace/WebViewApp/app/build/outputs/apk/debug/app-debug.apk
```

### 方式 2: 手动安装

1. 将 APK 文件复制到 Android 设备
2. 在设备上打开 APK 文件
3. 允许"安装未知来源应用"
4. 点击安装

### 方式 3: 下载到本地

```bash
cp /workspace/WebViewApp/app/build/outputs/apk/debug/app-debug.apk ~/Downloads/
```

## 重新构建

```bash
cd /workspace/WebViewApp

# Debug 版本
./gradlew assembleDebug

# Release 版本 (需要配置签名)
./gradlew assembleRelease
```

## 环境变量

项目已配置以下环境变量：

- **ANDROID_HOME**: `/opt/android-sdk`
- **JAVA_HOME**: `/usr/lib/jvm/java-17-openjdk-amd64`

## 功能列表

- ✅ JavaScript 支持
- ✅ DOM Storage 支持
- ✅ 地理位置支持
- ✅ 摄像头和文件上传支持
- ✅ 后退键回退页面
- ✅ 响应式布局
- ✅ 深色模式自动支持
- ✅ 混合内容支持 (HTTP/HTTPS)
- ✅ 双击退出提示

## 下一步

1. 部署您的网站（可使用 `website/index.html` 作为起点）
2. 修改 `WEBSITE_URL` 指向您的网站
3. 自定义应用图标和名称
4. 如需发布，配置 Release 签名
5. 重新构建 APK 并测试

## 在线预览

将 `website/index.html` 部署到任意 Web 服务器，或在本地使用 Python 快速启动：

```bash
cd /workspace/website
python3 -m http.server 8080
# 访问 http://localhost:8080
```

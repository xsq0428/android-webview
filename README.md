# WebView App

将网站打包成 Android 应用的项目

## 项目结构

```
WebViewApp/
├── app/
│   ├── src/main/
│   │   ├── java/com/example/webviewapp/
│   │   │   └── MainActivity.kt
│   │   ├── res/
│   │   │   ├── layout/activity_main.xml
│   │   │   ├── values/
│   │   │   │   ├── colors.xml
│   │   │   │   ├── strings.xml
│   │   │   │   └── themes.xml
│   │   └── AndroidManifest.xml
│   └── build.gradle.kts
├── gradle/wrapper/
│   └── gradle-wrapper.properties
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

## 使用说明

### 1. 修改网站地址

编辑 `app/src/main/java/com/example/webviewapp/MainActivity.kt`：

```kotlin
companion object {
    private const val WEBSITE_URL = "https://your-website.com" // 改为你的网站
}
```

### 2. 修改应用名称

编辑 `app/src/main/res/values/strings.xml`：

```xml
<string name="app_name">你的应用名称</string>
```

### 3. 替换应用图标

将图标文件放到以下目录：
- `app/src/main/res/mipmap-hdpi/ic_launcher.png`
- `app/src/main/res/mipmap-mdpi/ic_launcher.png`
- `app/src/main/res/mipmap-xhdpi/ic_launcher.png`
- `app/src/main/res/mipmap-xxhdpi/ic_launcher.png`
- `app/src/main/res/mipmap-xxxhdpi/ic_launcher.png`

### 4. 构建应用

#### 使用 Android Studio
1. 用 Android Studio 打开项目
2. `Build` → `Build Bundle(s) / APK(s)` → `Build APK(s)`
3. APK 生成位置：`app/build/outputs/apk/debug/app-debug.apk`

#### 使用命令行
```bash
# 进入项目目录
cd WebViewApp

# 生成 Debug APK
./gradlew assembleDebug

# 生成 Release APK
./gradlew assembleRelease
```

## 功能特性

- ✅ JavaScript 支持
- ✅ DOM Storage 支持
- ✅ 地理位置支持
- ✅ 摄像头和文件上传支持
- ✅ 后退键回退页面
- ✅ 响应式布局
- ✅ 深色模式支持
- ✅ 混合内容支持

## 依赖

- Kotlin 1.9.20
- Android Gradle Plugin 8.2.0
- Gradle 8.2
- 目标 SDK：34
- 最低 SDK：24

## 注意事项

### 签名配置（发布版本）

创建 `keystore.properties` 文件：

```properties
storePassword=密钥库密码
keyPassword=密钥密码
keyAlias=密钥别名
storeFile=/path/to/keystore.jks
```

### 使用网站源码

项目中已包含示例网站源码，位于 `../website/index.html`

如需使用，请：
1. 修改网站内容
2. 将网站部署到服务器
3. 更新 `WEBSITE_URL`

## 许可证

MIT License

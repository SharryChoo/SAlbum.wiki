## 安装指南
### 基本要求
- SPicturePicker 支持 API Level 19 或以上的平台

### 安装引入
Dependency | Version
---|---
SPicturePicker | [![](https://jitpack.io/v/SharryChoo/SPicturePicker.svg)](https://jitpack.io/#SharryChoo/SPicturePicker)
SToolbar | [![](https://jitpack.io/v/SharryChoo/SToolbar.svg)](https://jitpack.io/#SharryChoo/SToolbar)
SMedia:lib-media-recorder | [![](https://jitpack.io/v/SharryChoo/SMedia.svg)](https://jitpack.io/#SharryChoo/SMedia)
SMedia:lib-media-scamera | [![](https://jitpack.io/v/SharryChoo/SMedia.svg)](https://jitpack.io/#SharryChoo/SMedia)
SMedia:lib-media-opengles | [![](https://jitpack.io/v/SharryChoo/SMedia.svg)](https://jitpack.io/#SharryChoo/SMedia)

#### Step 1
Add it in your **module build.gradle** at the end of repositories
```
dependencies {
    ...
    // SPicturePicker dependencies
    implementation 'com.github.SharryChoo:SPicturePicker:+'
    // Core dependencies
    api "com.github.SharryChoo:SToolbar:+"
    api "com.github.SharryChoo.SMedia:lib-media-recorder:+"
    api "com.github.SharryChoo.SMedia:lib-scamera:+"
    api "com.github.SharryChoo.SMedia:lib-opengles:+"
     
    // Android dependencies
    implementation "androidx.constraintlayout:constraintlayout:+"
    implementation "androidx.appcompat:appcompat:+"
    implementation "androidx.recyclerview:recyclerview:+"
    implementation "com.google.android.material:material:+"
}
```

#### Step 2
Add it in your **root build.gradle** at the end of repositories
```
allprojects {
    repositories {
	...
	maven { url 'https://jitpack.io' }
    }
}
```
## 安装指南
### 基本要求
- SAlbum 支持 API Level 19 或以上的平台

### 安装引入
![SAlbum version](https://jitpack.io/v/SharryChoo/SAlbum.svg)

#### Step 1
Add it in your **module build.gradle** at the end of repositories
```
dependencies {
    ...
    // SAlbum dependencies
    implementation 'com.github.SharryChoo:SAlbum:+'
     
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
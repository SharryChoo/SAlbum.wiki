## SAlbum
SAlbum 是对 Android 端提供 **图片的选取、裁剪、拍摄和短视频录制等功能的图库框架**.

## 功能支持
- **图片的选取**
  - 支持 JPEG/PNG/WEBP/GIF 的选取
  - 图片加载引擎由用户自定义实现
- **图片的浏览**
  - 共享元素跳转动画
- **图像的裁剪**
- **相机的拍摄**
  - ~~CameraX-alpha4 尺寸选取存在问题, 暂时移除~~
  - 提供 1:1、4:3、16:9 的比例选择
     - 支持 CenterCrop 全屏预览
  - 通过自定义 Renderer, 可拓展水印滤镜等效果
- **视频的录制**
  - 视频
    - 使用 MediaCodec 实现 H.264 的硬编
    - 支持 1080p, 720p, 480p 的录制分辨率
  - 音频
    - PCM 数据获取使用 OpenSL ES, 支持 v7a
    - 使用 MediaCodec 硬编为 AAC
  - 使用 MediaMuxer 合并为 mp4 文件
- **视频的播放**
  - 考虑到依赖体积, 使用系统提供的 VideoView 实现

## 效果展示
下载体验 [Demo](https://raw.githubusercontent.com/SharryChoo/SAlbum/release/assert/SAlbum-1.0.0.apk)

### 资源选取
![资源选取](https://raw.githubusercontent.com/SharryChoo/SAlbum/release/assert/PicturePicker.jpg)

### 图像拍摄
![图像拍摄](https://raw.githubusercontent.com/SharryChoo/SAlbum/release/assert/PictureTaker.png)

### 视频录制
![视频录制](https://raw.githubusercontent.com/SharryChoo/SAlbum/release/assert/VideoRecord.png)

### 视频播放
![视频的播放](https://raw.githubusercontent.com/SharryChoo/SAlbum/release/assert/VideoPlay.jpg)

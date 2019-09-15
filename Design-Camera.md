## 相机功能实现
关于相机功能的实现, 其涉及到的技术栈比较深, 这里不打算详细的剖析, 仅做简要说明

### 相机的预览
相机的预览主要需要解决的问题如下
- 预览尺寸的选取
- 预览数据的加工
- 预览数据的渲染

#### 1. 尺寸的选取
为了提供不同场景的拍摄与录制需求, 提供了 1:1, 4:3, 16:9 等预览尺寸的选取, 并且每种尺寸均可以通过 CenterCrop 算法缩放至全屏大小

关于相机尺寸的选取, 笔者通过的算法是在指定尺寸的情况下, 选取该尺寸集合中与 View 控件大小相当的
- 关于为何使用此种算法, 请点击[查看博文](https://sharrychoo.github.io/blog/2019/08/17/opengl-es-2.0-practice-camera-size-choose-and-rotation.html)

#### 2. 预览数据的加工
相机输出的外部纹理 SurfaceTexture 是无法直接在其之上进行添加水印操作的, 因此笔者采取了先将 SurfaceTexture 绘制到带有纹理附件 FBO, 然后在 FBO 上进行水印与滤镜操作之后再输出到屏幕上的方式, 解决了这个问题, 关于水印的 Renderer 源码中提供了一个 [Sample](https://github.com/SharryChoo/SPicturePicker/blob/release/app/src/main/java/sharry/demo/picturepicker/WatermarkPreviewerRenderer.java)

#### 3. 预览数据的渲染
数据的渲染采取了 TextureView + OpenGL ES 的方式进行, 关于 TextureView 子线程 EGL 环境的搭建与渲染请查看[这篇博文](https://sharrychoo.github.io/blog/2019/08/18/opengl-es-2.0-practice-camera-surface-texture-renderer.html) 

### 视频的录制
关于视频的录制, 其分为入下几步
- 采集到的视频数据编码为 H.264
- 采集到的音频数据编码为 AAC
- 音视频合并, 使用 MediaMuxer

这里主要介绍一下音视频的采集与编码

#### 1. 视频数据的采集与编码
关于视频数据的采集的数据源提供方, 自然为 TextureView 上的 SurfaceTexture 了

笔者采用了共享 EGLContext 的方式, 将渲染到屏幕上的数据帧 swap 到 MediaCodec 创建的 Surface 上作为输入源进行 H.264 的编码
- 这种方式比起 ByteBuffer 少了数据从 Java 层拷贝到 Native 的过程, 并且能够保留滤镜和水印效果, 因此更为高效和适用

#### 2. 音频数据的采集与编码
音频数据的采集使用的是 OpenSL ES, 通过更接近底层的方式降低了音频录制延迟, 实现了更高性能的音频录制

编码成 ACC 同样使用的是 MediaCodec 硬编的方式, 这里就不再赘述了

### 相机的拍摄
关于相机的拍摄, 这里直接采用了类似截屏的方式, 获取 TextureView 上当前帧的图像数据
- 采用这种方式自然是无法拍摄出分辨率超高的照片, 但是却能够在不附加任何操作的情况下获取到预览时的水印和滤镜



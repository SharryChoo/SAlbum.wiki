## 数据源的获取
关于图片和视频数据源的获取, 由 ContentResolver 提供支持, 这里简单的介绍一下图片和视频的获取流程

### 图片数据源
关于图片, 我们所需的信息如下
- 图片的路径
- 图片添加到资源管理器中的时间
- 图片封装格式

根据所需信息, 通过 ContentResolver 构建 Query 如下
```
Uri uri = MediaStore.Images.Media.EXTERNAL_CONTENT_URI;
String[] projection = new String[]{
        MediaStore.Images.Media.DATA,
        MediaStore.Images.Media.DATE_ADDED,
        MediaStore.Video.Media.MIME_TYPE
};
String selection = MediaStore.Images.Media.MIME_TYPE + "=? or " +
        MediaStore.Images.Media.MIME_TYPE + "=? or " +
        MediaStore.Images.Media.MIME_TYPE + "=? or " +
        MediaStore.Images.Media.MIME_TYPE + "=?";
String[] selectionArgs = new String[]{
        MIME_TYPE_JPEG,
        MIME_TYPE_PNG,
        MIME_TYPE_WEBP,
        MIME_TYPE_GIF
};
String sortOrder = MediaStore.Images.Media.DATE_ADDED + " DESC";
return context.getContentResolver().query(uri, projection,
        selection, selectionArgs, sortOrder);
```
如此便获取到了一个 Query, 接下来便可以通过 Query 来查询我们所需的信息了
```
while (cursor.moveToNext()) {
    // 验证路径是否有效
    String picturePath = cursor.getString(cursor.getColumnIndex(MediaStore.Images.Media.DATA));
    if (TextUtils.isEmpty(picturePath)) {
        continue;
    }
    long date = cursor.getLong(cursor.getColumnIndex(MediaStore.Images.Media.DATE_ADDED));
    String mimeType = cursor.getString(cursor.getColumnIndex(MediaStore.Images.Media.MIME_TYPE));
    ......
}
```

### 视频数据源
视频需要采集的信息如下
- 视频路径
- 视频时长
- 添加到资源管理器中的时间
- 视频大小
- 视频封装格式
- 视频缩略图

Query 的构建方式与图片基本一致, 不同的是**视频缩略图的获取**, 这里采用了两种方案
- 通过 ContentResolver 获取视频的缩略图
- 通过 MediaMetadataRetriever 获取视频第一帧的 Bitmap 数据, 并保存到本地

当第一种方式无法获取到视频缩略图时, 会尝试使用第二种方式

### 性能优化
通过上面的分析, 我们知道在视频缩略图获取的过程, 若是使用第二种方式获取缩略图, 则会存在向磁盘写入数据的过程, 即使 Linux 内核设计上存在页缓存机制, 并不一定会直接落盘, 但终究是一个耗时的操作

这里采取了 **并发编程的思路**, 通过提升单位时间内 CPU 和 I/O 的利用率来降低来延迟
```
 /*
   key 为图片所在文件夹的绝对路径
   values 为 FolderModel 的对象
 */
ConcurrentHashMap<String, FolderModel> folders = new ConcurrentHashMap<>(16);
// 等待执行结束
try {
    // 创建计数器
    CountDownLatch latch = new CountDownLatch(supportVideo ? 2 : 1);
    // 获取图片数据
    mFetchPictureFuture = FETCH_EXECUTOR.submit(new PictureFetchRunnable(context, supportGif, folders, folderAll, latch));
    // 获取视频数据
    if (supportVideo) {
        mFetchVideoFuture = FETCH_EXECUTOR.submit(new VideoFetchRunnable(context, folders, folderAll, latch));
    }
    latch.await();
} catch (InterruptedException e) {
    // ignore.
} finally {
    // 注入数据
    folderModels.addAll(folders.values());
    // 回调完成
    callback.onFetched(folderModels);
}
```
## 共享元素的实现
关于共享元素的实现, 可以想到的方案如下
- 使用 Android 5.0 自带的共享元素动画
- 手动实现共享元素动画

这里笔者采取了方案二, 排除最显而易见的**版本兼容性**问题, 系统的共享元素无法应对如下场景

![SharedELement](https://i.loli.net/2019/09/15/tfh1QSxkJuEAsBV.gif)

- 入场动画: 页面 A 中的元素 A1 找寻页面 B 中的元素 B1 进行共享
- 页面 B 的操作: 页面 B 中进行了滑动操作, 此时展示在屏幕上的是 Bn
- 退场动画: 页面 B 中的元素 Bn 找寻页面 A 中的 An 进行共享

可以看到**系统的共享元素仅能够满足入场动画的需求, 但无法实现退场动画的需求**, 因此需要我们进行自定义实现

### 入场动画
入场动画的实现比较简单, 我们只需要在跳转到页面 B 时, 通过一个共享元素占位视图, 将其从页面 A 发起的位置, 缩放到 B 页面的中心位置即可
```
/**
 * Create enter animator for PictureWatcher.
 *
 * @param target exchange target.
 * @param data   origin data.
 */
static Animator createSharedElementEnterAnimator(View target, Bounds data) {
    int[] locations = new int[2];
    target.getLocationOnScreen(locations);
    target.setPivotX(0);
    target.setPivotY(0);
    AnimatorSet enterAnimators = new AnimatorSet();
    enterAnimators.playTogether(
            ObjectAnimator.ofFloat(target, "scaleX", data.width / (float) target.getWidth(), 1f),
            ObjectAnimator.ofFloat(target, "scaleY", data.height / (float) target.getHeight(), 1f),
            ObjectAnimator.ofFloat(target, "translationX", data.startX - locations[0], 0),
            ObjectAnimator.ofFloat(target, "translationY", data.startY - locations[1], 0)
    );
    enterAnimators.setInterpolator(new OvershootInterpolator(1f));
    enterAnimators.setDuration(300);
    return enterAnimators;
}
```
从这里可以看出其实是存在问题的, 页面 A 的图像是 CenterCrop 以展示的, 页面 B 的这个是需要以 fitCenter 的方式展示, **直接粗暴的进行缩放势必会在初始时引发形变**

事实也是如此, 不过得益于 300ms 的 duration, 因此人眼很难分辨出初始时的形变, 因此采用这种简单的方式可以满足动画需求

### 退场动画
退场动画想使用如同入场动画一般直接缩放的方式, 就很难满足效果需求了, 因为此时**页面 B 的共享元素是查看大图的状态, 从 fitCenter 到 centerCrop 势必会随着动画的进行出现形变, 很容易被人眼察觉, 因此想要完成退场动画需要从两个维度进行考量**
- 尺寸缩放动画
- 根据尺寸实时进行 CenterCrop 的动画
```
/**
 * Create exit animator for PictureWatcher.
 *
 * @param target exchange target.
 * @param data   origin data.
 */
static Animator createSharedElementExitAnimator(@Nullable ImageView target, Bounds data) {
    if (target == null) {
        return null;
    }
    Drawable drawable = target.getDrawable();
    if (drawable == null) {
        return null;
    }
    AnimatorSet exitAnimators = new AnimatorSet();
    // 1. 设置尺寸动画 ChangeBounds
    AnimatorSet boundsAnim = getBoundsChangedAnim(target, data);
    // 2. 设置缩放动画
    final ObjectAnimator matrixAnim = ObjectAnimator.ofObject(target, ANIMATED_IMAGE_MATRIX_PROPERTY,
            new MatrixEvaluator(),
            target.getImageMatrix(),
            centerCropMatrix(drawable.getIntrinsicWidth(), drawable.getIntrinsicHeight(),
                    data.width, data.height)
    );
    // 3. 拼装动画效果
    exitAnimators.playTogether(boundsAnim, matrixAnim);
    exitAnimators.setDuration(400);
    exitAnimators.setInterpolator(new DecelerateInterpolator());
    return exitAnimators;
}
```
上述代码仅为动画拼装的整体思路, 更多细节请[查看源码](https://github.com/SharryChoo/SPicturePicker/blob/release/lib-picturepicker/src/main/utils/com/sharry/lib/picturepicker/SharedElementHelper.java)

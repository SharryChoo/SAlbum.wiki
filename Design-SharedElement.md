## 共享元素的实现
关于共享元素的实现, 可以想到的方案如下
- 使用 Android 5.0 自带的共享元素动画
- 手动实现共享元素动画

这里笔者采取了方案二, 排除最显而易见的**版本兼容性**问题, **系统共享元素无法解决页面 B 退场时动态的找寻页面 A 的共享目标这个问题**
- 入场动画: 页面 A 中的元素 A1 找寻页面 B 中的元素 B1 进行共享
- 页面 B 的操作: 页面 B 中进行了滑动操作, 此时展示在屏幕上的是 Bn
- 退场动画: 页面 B 中的元素 Bn 找寻页面 A 中的 An 进行共享

![SharedELement](https://raw.githubusercontent.com/SharryChoo/SAlbum/release/assert/SharedElement.gif)

**很显然系统共享元素无法实现上述的效果**, 因此需要我们进行自定义实现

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
- 从 fitCenter 到 CenterCrop 的矩阵动画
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
    // 2. 设置矩阵动画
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
上述代码仅为动画拼装的整体思路, 更多细节请[查看源码](https://github.com/SharryChoo/SAlbum/blob/release/lib-album/src/main/utils/com/sharry/lib/album/SharedElementHelper.java)

### 解决系统共享元素无法处理的问题
在分析共享元素开始位置便给出了一个自定义共享元素的理由, 那就是**系统共享元素无法在页面 B 退场时动态的找寻页面 A 的共享目标**, 因此这个 问题转化为如何动态的找寻页面 A 的共享目标呢?
- 这里我们不妨考虑一下页面 A 与页面 B 是如何建立关联的呢? 它们之间唯一的关联便为使用的是同一个数据集合, 因此当页面 B 滑动到 position2 时, 它需要和页面 A 的 position2 的 View 进行共享

因此我们只需要获取到页面 A 上 position2 控件的位置和大小, 就可以进行退回共享了, 可以看到关键点在于如何计算 A 页面 position2 的位置与大小, 可以想到的方案如下
- 根据页面 A 传入页面 B 的共享元素入场动画控件的位置 position1, 再根据页面 B 滑动后的位置 position2 动态的算出页面 A position2 的位置
- 在页面 A 的 RecyclerView Layout 结束之后, 保存所有展示在屏幕上的 RecycleItem 的位置到静态数据缓存中, 页面 B 以 position2 为 
 key 在缓存中查找对应的 value, 若命中则执行共享元素退出动画, 若未命中则说明页面 A 上没有可与之共享的元素

这里笔者采取了方案二, 因为方案一想要根据 position1 计算出 position2 的位置必须要清楚页面 A 的布局, 如此一来页面 B 就要严重的依赖页面 A 的布局了, 若页面 A 布局变更了, 对应的算法势必要进行相应的修改, 维护成本过高

因此这里采用了方案二, 获取页面 A 展示控件信息的时机如下
```
class PikerItemDecoration extends RecyclerView.ItemDecoration {

    private final boolean cameraSupport;

    PikerItemDecoration(boolean cameraSupport) {
        this.cameraSupport = cameraSupport;
    }

    @Override
    public void onDraw(@NonNull Canvas c, @NonNull RecyclerView parent, @NonNull RecyclerView.State state) {
        super.onDraw(c, parent, state);
        // Cache view bounds.
        SharedElementHelper.CACHES.clear();
        for (int i = 0; i < parent.getChildCount(); i++) {
            View child = parent.getChildAt(i);
            int adapterPosition = parent.getChildAdapterPosition(child) + (cameraSupport ? -1 : 0);
            SharedElementHelper.CACHES.put(adapterPosition, SharedElementHelper.Bounds.parseFrom(
                    child, adapterPosition));
        }
    }

}
```
RecyclerView 的 ItemDecoration 即为一个天然的 hook 点, onDraw 方法的调用可以保证视图已经 layout 完毕了, 不会存在获取不到宽高的情况, 有了这个静态集合, 页面 B 就可以方便的找寻到页面 A 可与之进行退出共享的位置了
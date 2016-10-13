`CleanDialog` 是一个包含正确，错误，警告信息提示的dialog。如下图所示:

![](http://7xk0q3.com1.z0.glb.clouddn.com/dialog.gif)

## 使用

```Java
final CleanDialog dialog =
            new CleanDialog.Builder(DialogActivity.this).iconFlag(IconFlag.ERROR)
                .negativeButton("不去", new NegativeClickListener() {
                  @Override public void onNegativeClickListener(CleanDialog dialog1) {
                    dialog1.dismiss();
                  }
                })
                .positiveButton("去嘛", new PositiveClickListener() {
                  @Override public void onPositiveClickListener(CleanDialog dialog1) {
                    Intent intent =
                        new Intent(DialogActivity.this, SwipeRefreshLayoutActivity.class);
                    startActivity(intent);
                    dialog1.dismiss();
                  }
                })
                .title("哈哈哈哈哈哈哈哈哈哈哈哈哈哈哈哈哈哈哈哈哈哈哈哈哈哈哈哈哈哈哈哈")
                .negativeTextColor(Color.BLACK)
                .positiveTextColor(Color.BLACK)
                .builder();
        dialog.showDialog();

```

## 利用构建者模式，连续添加多个参数，用来构建一个复杂对象。

- `IconFlag`,包含三个不同的静态变量，包括`OK`,`ERROR`,`WARN`。可以根据`drawableRes`,设置头部自定义图标。
- `negativeButton`和`positiveButton`，设置两个按钮的的文字和点击事件监听。
- `negativeTextColor`和`positiveTextColor`设置两个按钮的文本颜色。
- `style`，设置dialog的风格。
- `positiveDrawable`和`negativeDrawable`,设置两个按钮的背景drawable。
- `title`,设置dialog的标题。

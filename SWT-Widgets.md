## SWT 控件

SWT中包含了很多常用的控件，如`Button`，`Text`，`Menu`等等。你可以从`org.eclipse.swt.widgets`或`org.eclipse.swt.custom`包中找到他们。通常情况下，控件都继承了`Widget`类或是`Control`类，由于SWT是调用JNI实现的，很多基础控件类都是不允许被继承重写的。下面这张图是从[SWT官网](http://www.eclipse.org/swt/widgets/)上截取的图片，你可以预览一下这些基本控件。

**[[images/image_swt_widgets.png]]**

### 1. 创建和添加

SWT中的控件，除了`Shell`，所有的控件的实例化都要有一个父容器（`Composite`），实例化之后，这个控件就被自动添加到了父容器中，这点和`swing`不太一样，不需要单独的`add()`方法。除此之外，实例化的时候还有一个`int`类型的`style`值，这个`style`值一般都在`org.eclipse.swt.SWT`类中定义，是用来指定一个控件的不同的外表和风格，通常在控件类的`javadoc`中会注明该控件所有可能的风格，默认情况也可以用`SWT.NONE`来代替。

比如：

    new Button(parent, SWT.NONE); //按钮
    new Button(parent, SWT.PUSH); //按钮，同上
    new Button(parent, SWT.CHECK); //复选框
    new Button(parent, SWT.RADIO|SWT.BORDER); //单选框

### 2. 事件添加与处理

## SWT 控件

SWT中包含了很多常用的控件，如按钮，文本，菜单等等。你可以从org.eclipse.swt.widgets或org.eclipse.swt.custom包中找到他们。通常情况下，控件都继承了Widget类或是Control类，由于SWT是调用JNI实现的，很多基础控件类都是不允许被继承重写的。下面这张图是从[SWT官网](http://www.eclipse.org/swt/widgets/)上截取的图片，你可以预览一下这些基本控件。

**[[images/image_swt_widgets.png]]**


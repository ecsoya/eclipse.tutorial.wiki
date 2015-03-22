`Layout`是用来控制容器（`Composite`）中控件的位置（`position`）和大小（`size`）的机制，前面我们也有提到，如果一个控件没有设置大小，它的默认值是0，就不会显示在界面中（`SWT`不像`swing/JavaFX`那样会给控件自动分配大小）。

既然说了控件的位置和大小，有一张图你一定会感兴趣：

**[[images/GeneralTerms.jpg]]**

`SWT`中提供了一些标准的`Layout`类，当然，你也可以自定义一些`Layout`，但所有的`Layout`都必须继承自`org.eclipse.swt.widgets.Layout`类。

先看看SWT中的标准的Layout吧：

### 1. FillLayout

### 2. RowLayout

### 3. GridLayout

### 4. FormLayout


参考资料：

* [Understanding Layouts](http://www.eclipse.org/articles/article.php?file=Article-Understanding-Layouts/index.html)
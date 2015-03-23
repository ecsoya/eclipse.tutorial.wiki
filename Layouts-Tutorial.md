`Layout`是用来控制容器（`Composite`）中控件的位置（`position`）和大小（`size`）的机制，前面我们也有提到，如果一个控件没有设置大小，它的默认值是0，就不会显示在界面中（`SWT`不像`swing/JavaFX`那样会给控件自动分配大小）。

既然说了控件的位置和大小，有一张图你一定会感兴趣：

**[[images/GeneralTerms.jpg]]**

`这张图详细的描述了Composite（图上是一个TabFolder）的位置相关的属性。`
  * `location：这个Composite的位置`。
  * `clientArea：这个Composite用来放置子控件的区域`。
  * `trim：这个控件用来放置抬头或标题的区域（普通的Composite没有此区域，像Shell，Group，TabFolder这些Composite都有）`。
  * `horizontal margin：水平方向的留白区域，左右两边都有，并且相同。`
  * `vertical margin`：垂直方向的留白区域，上下两边都有，并且相同。`
  * `horizontal spacing：水平方向上两个相邻控件之间的留白区域。`
  * `vertical spacing：垂直方向上两个相邻控件之间的留白区域。`

`SWT`中提供了一些标准的`Layout`类，当然，你也可以自定义一些`Layout`，但所有的`Layout`都必须继承自`org.eclipse.swt.widgets.Layout`类。

***
先看看SWT中的标准的Layout吧：`org.eclipse.swt.layout.*`

  * [FillLayout](https://github.com/ecsoya/eclipse.tutorial/wiki/FillLayout-Tutorial)
  * [RowLayout](https://github.com/ecsoya/eclipse.tutorial/wiki/RowLayout-Tutorial)
  * [GridLayout](https://github.com/ecsoya/eclipse.tutorial/wiki/GridLayout-Tutorial)
  * [FormLayout](https://github.com/ecsoya/eclipse.tutorial/wiki/FormLayout-Tutorial)

### 1. FillLayout
    
所有的控件都排列在**同一行**或**同一列**，并且**大小相等**。

参数说明：
  * `type: SWT.HORIZONTAL或SWT.VERTICAL，FillLayout的类型，默认值为SWT.HORIZONTAL(水平方向或按行排列)。`
  * `marginWidth：水平方向两边的留白空间，左右两边的大小相同，默认为0。`
  * `marginHeight：垂直方向的两边的留白空间，上下两边的大小相同，默认为0。`
  * `spacing：相邻两个控件之间的距离，默认为0。`
    
### 2. RowLayout

所有的控件按行或列排列。

参数说明：
  * type：SWT.HORIZONTAL或SWT.VERTICAL，FillLayout的类型，默认值为SWT.HORIZONTAL(水平方向或按行排列)。
  * marginWidth：水平方向两边的留白空间，左右两边的大小相同，默认为0。
　* marginHeight：垂直方向的两边的留白空间，上下两边的大小相同，默认为0。
  * marginLeft：位于左边界和控件之间的额外的留白区域，默认值为3。
  * marginTop：位于上边界与控件之间的额外的留白区域，默认值为3。
  * marginRight：位于右边界与控件之间的额外的留白区域，默认值为3。
  * marginBottom：位于下边界与控件之间的额外的留白区域，默认值为3。
  * wrap：当容器的大小改变而里面的控件不能显示在同一行或同一列时，需不需要自动换行或列。默认值为true。
  * fill：当设置为true时，如果按水平方向排列，则同一行上所有的控件的高度（height）一致；如果按垂直方向排列，同一列上的所有控件的宽度（width）一致。当设置为false时，则控件的高度或宽度保持自己的最小值。默认值为false。
  * justify：当设置为true时，同一列（行）上的所有控件平均分配行（列）的空间。反之，则是按控件的顺序和最小值排列。
  * center：
  * pack：
  * spacing：相邻的两个控件之间的距离，默认值为3。

### 3. GridLayout

### 4. FormLayout

***
参考资料：

* [Understanding Layouts](http://www.eclipse.org/articles/article.php?file=Article-Understanding-Layouts/index.html)
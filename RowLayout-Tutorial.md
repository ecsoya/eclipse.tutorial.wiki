> 简介：`所有的控件按行或列排列`。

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

参数设置效果：

**[[images/image_swt_rowlayout.gif]]**
`Table`是一个很常见的组件，`eclipse`的很多`视图（View）`中都有`Table`的身影，比如`Problems`，`Error Log`等等。在`SWT`中`Table`是通过`org.eclipse.swt.widgets.Table`，`org.eclipse.swt.widgets.TableItem`以及`org.eclipse.swt.widgets.TableColumn`来实现的。

我们先来上一张图看看：

**[[images/image_swt_table.png]]**

### 怎么创建Table？接下来我们就一步一步去创建一个Table出来。

_**第一步. 初始化**_：

        Display display = new Display();
		Shell shell = new Shell(display);

		shell.setText("Table Tutorial");
		shell.setSize(400, 200);

		GridLayout layout = new GridLayout(2, true);
		layout.marginWidth = 10;
		layout.marginHeight = 10;
		layout.horizontalSpacing = 10;
		layout.verticalSpacing = 0;
		shell.setLayout(layout);

		new Label(shell, SWT.NONE).setText("Table with default style");
		new Label(shell, SWT.NONE).setText("Table with SWT.CHECK style");

		// Table with default style
		Table table1 = new Table(shell, SWT.BORDER);
		table1.setLayoutData(new GridData(SWT.FILL, SWT.FILL, true, true));

		// Table with SWT.CHECK style
		Table table2 = new Table(shell, SWT.CHECK | SWT.BORDER);
		table2.setLayoutData(new GridData(SWT.FILL, SWT.FILL, true, true));

		shell.open();

		while (!shell.isDisposed()) {
			if (!display.readAndDispatch()) {
				display.sleep();
			}
		}
		display.dispose();

如上代码，我们创建了两个Table，一个是默认的，一个是实现了SWT.CHECK的，看图：

**[[images/image_swt_table2.png]]**

咦？怎么什么都没有，空白的！是的，我们还没有给他们添加东西呢。

_**第二步. 添加Table里面的内容（TableItem）**_：

给table1添加5行：
    
        // Add 5 table items.
		for (int i = 0; i < 5; i++) {
			TableItem item = new TableItem(table1, SWT.CENTER);
			item.setText("default-item " + i);
		}

给table2添加5行

        // Add 5 table items.
		for (int i = 0; i < 5; i++) {
			TableItem item = new TableItem(table2, SWT.CENTER);
			item.setText("check-item " + i);
		}

再来看一看：

**[[images/image_swt_table3.png]]**

怎么样？有东西了吧？

嗯，我知道了原来SWT.CHECK是给每一行前面加了一个可选框啊！

但是，好像还缺点啥啊！Table是不是应该加个表头什么的啊？

嘿嘿，行，就给他设置个表头吧。

_**第三步.设置表头（TableColumn）**_

给table1添加一列：

		// Add table column
		TableColumn nameColumn = new TableColumn(table1, SWT.CENTER);
		nameColumn.setText("Name");

给table2也添加一列：

		// Add table column
		TableColumn optionColumn = new TableColumn(table2, SWT.CENTER);
		optionColumn.setText("Option");

看看效果如何？

**[[images/image_swt_table4.png]]**

噢噢，怎么回事？怎么又成小白了？

哈哈，别着急，我来告诉你为什么！

TableColumn在初始化的时候，将自己的宽度设为0了，其实，现在Table里面不是没有东西，而是被隐藏了。我们需要给TableColumn设置一个足够大的宽度就可以了。

试试把下面2句加进去吧：

		nameColumn.setWidth(50);

		optionColumn.setWidth(50);

这下怎么样？

**[[images/image_swt_table5.png]]**

出来了吧？

内容是出来了，可是我们添加的表头呢？还是没有显示啊？

哦，忘了告诉你了，Table在默认情况下是不显示表头的，我们还需要加一行代码：

		// Make herder visible
		table1.setHeaderVisible(true);

		// Make herder visible
		table2.setHeaderVisible(true);

图呢？

**[[images/image_swt_table6.png]]**

终于搞定了！

不过好单调啊，能不能加点图片什么的装饰一下？

当然可以了！

_**第四步.设置图片**_

    tableItem.setImage(image);
    tableColumn.setImage(image);

此处只是写出了方法，并没有具体的代码示例，效果可以如下图：

**[[images/image_swt_table7.png]]**

至此，两个简单的Table就算完成了。有没有问题？

没有？

那么好，我有几个问题：

1. `如何让Table显示成单元格？`
2. `能不能添加多个TableColumn？如果能，TableItem又怎么设置？`
3. `TableColumn能不能移动？改变位置？`
4. `TableColumn能不能缩放？改变宽度？`
5. `能不能点击TableColumn实现排序？` 

这些问题其实都很简单，多看看Javadoc或是参考资料中的示例就能找到答案。
***
### 一个关于SWT.VIRTUAL的示例

***
### 事件监听


***
参考资料：
  * [Table, TableItem, TableColumn snippets](http://www.eclipse.org/swt/snippets/#table)
  * 如果想了解更多的关于设置颜色，字体等其它属性的相关内容，请移步至[控件的通用设置](https://github.com/ecsoya/eclipse.tutorial/wiki/Common-Properties-Tutorial)。
  * 如果想了解更多的关于`Layout`和`LayoutData`的相关内容，请移步至[布局管理器](https://github.com/ecsoya/eclipse.tutorial/wiki/Layouts-Tutorial)。
  * [SWT Example: ControlExample](http://www.eclipse.org/swt/examples.php)
  * [Sample code and further information](http://www.eclipse.org/swt/)

***

上一篇：[DateTime Tutorial](https://github.com/ecsoya/eclipse.tutorial/wiki/DateTime-Tutorial)
下一篇：[Tree Tutorial](https://github.com/ecsoya/eclipse.tutorial/wiki/Tree-Tutorial)
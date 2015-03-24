一般情况下，`Combo`是一个只能从给定的多个选项中选择一个的单项选择框。`Combo`有两种风格一种是下拉式的（`SWT.DROP_DOWN`），一种是列表式的（`SWT.SIMPLE`）。下拉式的（`SWT.DROP_DOWN`）`Combo`如果不是只读（`SWT.READ_ONLY`）的，它会继承[Text](https://github.com/ecsoya/eclipse.tutorial/wiki/Text-Tutorial)的所有属性。

还是先通过一段示例来看看吧：

		Display display = new Display();
		Shell shell = new Shell(display);

		shell.setText("Combo Tutorial");
		shell.setSize(300, 200);

		shell.setLayout(new RowLayout(SWT.VERTICAL));
		
		Combo dropDown = new Combo(shell, SWT.DROP_DOWN);
		for (int i = 0; i < 5; i++) {
			dropDown.add("drop-down -" + i);
		}
		dropDown.select(2);
		
		Combo simple = new Combo(shell, SWT.SIMPLE);
		for (int i = 0; i < 5; i++) {
			simple.add("simpe-item-" + i);
		}
		simple.select(3);

		shell.open();

		while (!shell.isDisposed()) {
			if (!display.readAndDispatch()) {
				display.sleep();
			}
		}
		display.dispose();

运行之后如图：

**[[images/image_swt_combo1.png]]**

***
### 需要注意的问题

 * `只读（SWT.READ_ONLY）属性只对下拉式（SWT.DROP_DOWN）Combo有用，而列表式（SWT.SIMPLE）Combo不能设置为只读。`
 * `若非只读，Combo的可编辑的Text会支持Text控件的所有的属性，包括事件监听和处理。`
 * `Combo的选项只支持非空的字符串，操作方法有：add(String), remove(index), remove(start, end)，getItems()，getItem(index)等。`
 * `Combo的选择项的设置和读取都是通过选项的索引值（index）来完成的，比如：select(index)和getSelectionIndex()。`

***
### 事件监听

***


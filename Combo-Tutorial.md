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

***
### 事件监听

***


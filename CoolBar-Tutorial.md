`CoolBar`和[ToolBar](https://github.com/ecsoya/eclipse.tutorial/wiki/ToolBar-Tutorial)有点类似，一般都是用在创建工具栏上，不过，`CoolBar`的功能更加丰富，`CoolItem`可以在`CoolBar`上面自由的拖拽，隐藏等等。它是由`org.eclipse.swt.widgets.CoolBar`和`org.eclipse.swt.widgets.CoolItem`实现的。

我们先看一个简单的示例吧：

		Display display = new Display();
		final Shell shell = new Shell(display);

		shell.setText("CoolBar Tutorial");
		shell.setSize(300, 200);

		shell.setLayout(new RowLayout());

		final Image taskImage = new Image(display,
				CoolBarTutorial.class.getResourceAsStream("task.gif"));

		final CoolBar coolBar = new CoolBar(shell, SWT.HORIZONTAL | SWT.FLAT);

		for (int i = 0; i < 5; i++) {
			CoolItem item = new CoolItem(coolBar, SWT.NONE);
			Button control = new Button(coolBar, SWT.NONE);
			control.setImage(taskImage);
			control.setText("Button - " + i);
			item.setControl(control);
			Point size = control.computeSize(SWT.DEFAULT, SWT.DEFAULT);
			item.setPreferredSize(item.computeSize(size.x, size.y));
		}
		coolBar.setWrapIndices(new int[] { 1, 3 });
		coolBar.pack();
		shell.open();

		while (!shell.isDisposed()) {
			if (!display.readAndDispatch()) {
				display.sleep();
			}
		}
		taskImage.dispose();
		display.dispose();

如图：

**[[images/image_swt_coolbar1.png]]**

### 要点

1. CoolBar也分为水平的（SWT.HORIZONTAL）和垂直（SWT.VERTICAL）的两种。
2. 
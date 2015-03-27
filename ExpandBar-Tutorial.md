`ExpandBar`是一个可展开和收缩的组件，以前的`Windos XP`系统中文件管理器的左侧栏中就用这种组件。SWT中是通过`org.eclipse.swt.widgets.ExpandBar`和`ExpandItem`来实现的。

先看一段示例：

		Display display = new Display();
		Shell shell = new Shell(display);

		shell.setText("ExpandBar Tutorial");
		shell.setSize(300, 200);

		shell.setLayout(new FillLayout());

		final Image taskImage = new Image(display,
				ExpandBarTutorial.class.getResourceAsStream("task.gif"));

		ExpandBar expandBar = new ExpandBar(shell, SWT.NONE);

		ExpandItem item1 = new ExpandItem(expandBar, SWT.NONE);
		item1.setText("Expanded item");
		Composite control = new Composite(expandBar, SWT.NONE);
		control.setLayout(new RowLayout(SWT.VERTICAL));
		new Label(control, SWT.NONE).setImage(display
				.getSystemImage(SWT.ICON_INFORMATION));
		new Label(control, SWT.NONE).setImage(display
				.getSystemImage(SWT.ICON_ERROR));
		item1.setControl(control);
		item1.setHeight(control.computeSize(SWT.DEFAULT, SWT.DEFAULT).y);
		item1.setExpanded(true);
		item1.setImage(taskImage);

		ExpandItem item2 = new ExpandItem(expandBar, SWT.NONE);
		item2.setText("Collapsed item");
		control = new Composite(expandBar, SWT.NONE);
		control.setLayout(new RowLayout(SWT.VERTICAL));
		new Label(control, SWT.NONE).setImage(display
				.getSystemImage(SWT.ICON_WORKING));
		new Label(control, SWT.NONE).setImage(display
				.getSystemImage(SWT.ICON_QUESTION));
		item2.setControl(control);
		item2.setHeight(control.computeSize(SWT.DEFAULT, SWT.DEFAULT).y);
		item2.setImage(taskImage);

		shell.open();

		while (!shell.isDisposed()) {
			if (!display.readAndDispatch()) {
				display.sleep();
			}
		}
		taskImage.dispose();
		display.dispose();

如图：

**[[images/image_swt_expandbar.png]]**


TabFolder是一个支持多页签的容器，每一个页签都是一个TabItem，而每一个TabItem都必须设置一个Control来添加具体的内容。

看一个示例：

		Display display = new Display();
		Shell shell = new Shell(display);
		shell.setText("TabFolder Tutorial");
		shell.setLayout(new FillLayout());

		TabFolder folder = new TabFolder(shell, SWT.TOP);
		for (int i = 0; i < 3; i++) {
			TabItem item = new TabItem(folder, SWT.NONE);
			item.setText("item " + i);

			Label label = new Label(folder, SWT.NONE);
			label.setText("Add control here.");
			item.setControl(label);
		}
		folder.setSelection(1);

		shell.setSize(300, 200);
		shell.open();
		while (!shell.isDisposed()) {
			if (!display.readAndDispatch()) {
				display.sleep();
			}
		}
		display.dispose();

如图：

**[[images/image_swt_tabfolder.png]]**


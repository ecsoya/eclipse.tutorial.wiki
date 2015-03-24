List和上一篇讲过的列表式（SWT.SIMPLE）Combo类似，都是用来从一堆选项中选择可用项的。不过List分为单选的（SWT.SINGLE）和可多选的(SWT.MULTI)两类。

闲话少说，引例为证：

		Display display = new Display();
		Shell shell = new Shell(display);

		shell.setText("List Tutorial");
		shell.setSize(300, 200);

		shell.setLayout(new RowLayout(SWT.VERTICAL));

		List list1 = new List(shell, SWT.SINGLE | SWT.BORDER);
		for (int i = 0; i < 5; i++) {
			list1.add("single-selection-" + i);
		}
		list1.select(2);

		List list2 = new List(shell, SWT.MULTI | SWT.BORDER | SWT.V_SCROLL);
		list2.setLayoutData(new RowData(SWT.DEFAULT, 60));
		for (int i = 0; i < 5; i++) {
			list2.add("multi-selection-" + i);
		}
		list2.select(2, 3);

		shell.open();

		while (!shell.isDisposed()) {
			if (!display.readAndDispatch()) {
				display.sleep();
			}
		}
		display.dispose();

如图：

**[[images/image_swt_list1.png]]**


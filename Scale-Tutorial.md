刻度条（Scale）比较简单，分为水平的（SWT.HORIZONTAL）和垂直的（SWT.VERTICAL）两种。

		Display display = new Display();
		Shell shell = new Shell(display);

		shell.setText("Scale Tutorial");
		shell.setSize(300, 200);

		shell.setLayout(new RowLayout(SWT.VERTICAL));

		Scale vScale = new Scale(shell, SWT.VERTICAL);

		Scale hScale = new Scale(shell, SWT.HORIZONTAL);

		shell.open();

		while (!shell.isDisposed()) {
			if (!display.readAndDispatch()) {
				display.sleep();
			}
		}
		display.dispose();

如图：

**[[images/image_swt_scale1.png]]**


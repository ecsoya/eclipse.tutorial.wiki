Spinner和前两篇中的[Scale](https://github.com/ecsoya/eclipse.tutorial/wiki/Scale-Tutorial)和[Slider](https://github.com/ecsoya/eclipse.tutorial/wiki/Slider-Tutorial)的用法也非常相似，不过它可以用来设置一些复杂的数值（如float型的或是double型的）。

		Display display = new Display();
		Shell shell = new Shell(display);

		shell.setText("Spinner Tutorial");
		shell.setSize(300, 200);

		shell.setLayout(new RowLayout(SWT.VERTICAL));

		final Spinner spinner = new Spinner(shell, SWT.BORDER);
		spinner.setMinimum(-10000);
		spinner.setMaximum(10000);
		spinner.setDigits(2);
		spinner.setSelection(-248);

		shell.open();

		while (!shell.isDisposed()) {
			if (!display.readAndDispatch()) {
				display.sleep();
			}
		}
		display.dispose();

如图：

**[[images/image_swt_spinner.png]]**


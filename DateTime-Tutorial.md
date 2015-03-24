`DateTime`是用来显示与日期相关的年，月和日的组件。它相对比较简单，我们通过一个示例来完整的学习它：

		Display display = new Display();
		Shell shell = new Shell(display);

		shell.setText("DateTime Tutorial");

		shell.setLayout(new GridLayout(2, false));

		new Label(shell, SWT.NONE).setText("Date: ");
		new DateTime(shell, SWT.DATE);
		new Label(shell, SWT.NONE).setText("Date(Long): ");
		new DateTime(shell, SWT.DATE | SWT.LONG);
		new Label(shell, SWT.NONE).setText("Date(Medium): ");
		new DateTime(shell, SWT.DATE | SWT.MEDIUM);
		new Label(shell, SWT.NONE).setText("Date(Short): ");
		new DateTime(shell, SWT.DATE | SWT.SHORT);

		new Label(shell, SWT.NONE).setText("Date(Drop Down): ");
		new DateTime(shell, SWT.DATE | SWT.DROP_DOWN);

		new Label(shell, SWT.NONE).setText("Time: ");
		new DateTime(shell, SWT.TIME);
		new Label(shell, SWT.NONE).setText("Time(Short): ");
		new DateTime(shell, SWT.TIME | SWT.SHORT);

		new Label(shell, SWT.NONE).setText("Calendar: ");
		new DateTime(shell, SWT.CALENDAR);

		shell.open();
		shell.pack();

		while (!shell.isDisposed()) {
			if (!display.readAndDispatch()) {
				display.sleep();
			}
		}
		display.dispose();

效果如图：

**[[images/image_swt_datetime.png]]**


Text是一个允许用户输入文本的控件，org.eclipse.swt.widgets.Text提供了不同风格的Text。如单行的，多行的，只读的，输入密码的，搜索框等。
我们先通过一段代码来做个初步的认识：

        Display display = new Display();
		Shell shell = new Shell(display);

		shell.setText("Text Tutorial");
		shell.setSize(300, 200);

		shell.setLayout(new RowLayout(SWT.VERTICAL));

		Text text1 = new Text(shell, SWT.NONE);
		text1.setText("Default Text");

		Text text2 = new Text(shell, SWT.BORDER);
		text2.setText("Text with border");

		Text text3 = new Text(shell, SWT.MULTI |SWT.BORDER);
		text3.setText("Text with multi lines\nAuto wrapped.");
		
		Text text4 = new Text(shell, SWT.PASSWORD |SWT.BORDER);
		text4.setText("123456");
		
		Text text5 = new Text(shell, SWT.READ_ONLY | SWT.BORDER);
		text5.setText("Read only Text");
		
		Text text6 = new Text(shell, SWT.SEARCH | SWT.BORDER);
		text6.setText("Search Text");

		shell.open();

		while (!shell.isDisposed()) {
			if (!display.readAndDispatch()) {
				display.sleep();
			}
		}
		display.dispose();

运行后的效果图：

**[[images/image_swt_text1.png]]**



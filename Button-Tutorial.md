`org.eclipse.swt.widgets.Button`类能创建五种类型的按钮，他们分别是：
  * 按钮（Button）：SWT.PUSH
  * 复选框（CheckBox）：SWT.CHECK
  * 单选框（RadioBox）：SWT.RADIO
  * 复选按钮（Toggle）:SWT.TOGGLE
  * 箭头（Arrow）：SWT.ARROW

先来一段代码看看它们：

        Display display = new Display();
		Shell shell = new Shell(display);

		shell.setText("Button Tutorial");
		shell.setSize(300, 200);

		shell.setLayout(new GridLayout(2, true));
		
		//Button
		new Button(shell, SWT.PUSH).setText("Button1");
		new Button(shell, SWT.PUSH).setText("Button2");
		
		//CheckBox
		new Button(shell, SWT.CHECK).setText("CheckBox1");
		Button checkBox = new Button(shell, SWT.CHECK);
		checkBox.setText("CheckBox2");
		checkBox.setSelection(true);
		
		//RadioBox
		new Button(shell, SWT.RADIO).setText("RadioBox1");
		Button radioBox = new Button(shell, SWT.RADIO);
		radioBox.setText("RadioBox2");
		radioBox.setSelection(true);
		
		//Toggle
		new Button(shell, SWT.TOGGLE).setText("Toggle1");
		Button toggle = new Button(shell, SWT.TOGGLE);
		toggle.setText("Toggle2");
		toggle.setSelection(true);
		
		//Arrow
		new Button(shell, SWT.ARROW|SWT.LEFT);
		new Button(shell, SWT.ARROW|SWT.RIGHT);
		new Button(shell, SWT.ARROW|SWT.TOP);
		new Button(shell, SWT.ARROW|SWT.BOTTOM);
		shell.open();

		while (!shell.isDisposed()) {
			if (!display.readAndDispatch()) {
				display.sleep();
			}
		}
		display.dispose();
		
运行之后的效果如下：

**[[images/image_swt_button1.png]]**



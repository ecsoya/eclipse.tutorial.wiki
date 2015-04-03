虽然所有的Composite都可以添加PaintListener，然后通过paintEvent支持自定义的画图，但SWT还是引入了专门用来画图的类org.eclipse.swt.widgets.Canvas。

请看下面一段示例：

		final Display display = new Display();
		final Shell shell = new Shell(display);

		shell.setText("Canvas Tutorial");
		shell.setSize(300, 200);
		shell.setLayout(new FillLayout());

		Canvas canvas = new Canvas(shell, SWT.BORDER);
		canvas.addPaintListener(new PaintListener() {

			@Override
			public void paintControl(PaintEvent e) {
				GC gc = e.gc;
				gc.setBackground(display.getSystemColor(SWT.COLOR_BLUE));
				gc.fillRectangle(1, 1, 50, 50);

				gc.setBackground(display.getSystemColor(SWT.COLOR_GREEN));
				gc.setForeground(display.getSystemColor(SWT.COLOR_RED));
				gc.drawText("Text: Foxes vs. Dogs", 85, 25);

				gc.setForeground(display.getSystemColor(SWT.COLOR_YELLOW));
				gc.drawOval(150, 100, 50, 50);
			}
		});
		shell.open();

		while (!shell.isDisposed()) {
			if (!display.readAndDispatch()) {
				display.sleep();
			}
		}
		display.dispose();

如图：

**[[images/image_swt_canvas.png]]**

### Canvas支持的特殊的style。

1. SWT.NO_BACKGROUND：
2. SWT.NO_REDRAW_RESIZE：
3. SWT.NO_MERGE_PAINTS：
4. 
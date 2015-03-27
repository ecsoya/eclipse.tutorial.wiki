进度条（`ProgressBar`）除了可以是水平的（`SWT.HORIZONTAL`）也可以是垂直的（`SWT.VERTICAL`）之外，有两种分格，一种是`SWT.SMOOTH`，还有一种是`SWT.INDETERMINATE`，默认情况是`SWT.SMOOTH`。

* **SWT.SMOOTH**：`进度条可以设置最大值，最小值以及当前的进度（Selection），只有进度值发生变化时，进度条才会更新。`
* **SWT.INDETERMINATE**：`进度条会一直滚动显示，最大值，最小值和进度值都对它无效。`

先看一段示例：

		final Display display = new Display();
		final Shell shell = new Shell(display);

		shell.setText("ProgressBar Tutorial");
		shell.setSize(315, 200);

		shell.setLayout(new GridLayout(2, false));

		// SWT.DEFAULT | SWT.SMOOTH
		final ProgressBar smoothBar = new ProgressBar(shell, SWT.SMOOTH);
		smoothBar.setMaximum(100);
		smoothBar.setSelection(30);

		new Label(shell, SWT.NONE).setText("SWT.SMOOTH");

		// SWT.INDETERMINATE
		new ProgressBar(shell, SWT.INDETERMINATE);
		new Label(shell, SWT.NONE).setText("SWT.INDETERMINATE");

		shell.open();

		while (!shell.isDisposed()) {
			if (!display.readAndDispatch()) {
				display.sleep();
			}
		}
		display.dispose();

如图：

**[[images/image_swt_progressbar.png]]**


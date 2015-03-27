TaskBar是系统任务栏，一般情况下，程序运行起来之后，在系统任务栏上都会有一个任务图标，用来快速切换任务。SWT提供了一些可以自定义这个任务图标的方法。

第一步：要通过Display取得当前的系统任务栏（TaskBar）

    TaskBar taskBar = display.getSystemTaskBar();

第二步：取得当前程序或是窗口的具体的任务图标（TaskItem）。

		TaskItem item = taskBar.getItem(shell);
		if (item == null) {
			item = taskBar.getItem(null);
		}
第三步：如果TaskItem不是空的，就可以进行一下设置了：

  * `item.setOverlayImage(display.getSystemImage(SWT.ICON_ERROR));` **[[images/image_swt_taskbar_overlayimage.png]]**
  * `item.setOverlayText("OK");` **[[images/image_swt_taskbar_overlaytext.png]]**
  * `item.setProgress(50);`
  * `item.setProgressState(SWT.NORMAL);` **[[images/image_swt_taskbar_normal.png]]** 
  * `item.setProgressState(SWT.ERROR);` **[[images/image_swt_taskbar_error.png]]**
  * `item.setProgressState(SWT.PAUSED);` **[[images/image_swt_taskbar_paused.png]]**


Shell在前面的章节中已经经常出现，想你也不太陌生了，它就是用来创建窗口的。在这里主要讲讲Shell的不同类型的style。

### Decoration Styles

1. **SWT.NO_TRIM**：`没有任何装饰的窗口，如标题栏，边框等。` 

**[[images/image_swt_shell_no_trim.png]]**

2. **SWT.CLOSE**：`有标题栏和边框的窗口，并且在右上角有一个关闭按钮。` 

**[[images/image_swt_shell_close.png]]**

3. **SWT.TITLE**：`有标题栏和边框的窗口，能设置标题。` 

**[[images/image_swt_shell_title.png]]**

4. **SWT.MIN**：`有标题栏和边框的窗口，有最小化，最大化（不可用）和关闭的按钮。` 

**[[images/image_swt_shell_min.png]]**

5. **SWT.MAX**：`有标题栏和边框的窗口，有最小化（不可用），最大化和关闭的按钮。` 

**[[images/image_swt_shell_max.png]]**

6. **SWT.BORDER**：`有普通边框的窗口。` 

**[[images/image_swt_shell_border.png]]**

7. **SWT.RESIZE**：`有边框的窗口，窗口可以调整大小。` 

**[[images/image_swt_shell_resize.png]]**

8. **SWT.ON_TOP**：`窗口在所有窗口的最上面，且任务栏上没有图标，与Menu类似。` 

**[[images/image_swt_shell_on_top.png]]**

9. **SWT.TOOL**：`有普通边框(各边的线宽为1个像素)的窗口。` 

**[[images/image_swt_shell_tool.png]]**

10. **SWT.SHEET**：`标题栏，边框都有的完整的窗口。` 

**[[images/image_swt_shell_sheet.png]]**

11. **SWT.SHELL_TRIM**：`相当于SWT.CLOSE | SWT.TITLE | SWT.MIN | SWT.MAX | SWT.RESIZE。` 

**[[images/image_swt_shell_shell_trim.png]]**

12. **SWT.DIALOG_TRIM**：`相当于SWT.TITLE | SWT.CLOSE | SWT.BORDER。` 

**[[images/image_swt_shell_dialog_trim.png]]**

### Modal Styles
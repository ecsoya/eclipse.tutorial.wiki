标签（Label）一般情况下，就是用来显示一段文字或是图片的控件。在SWT中Label的实现类是`org.eclipse.swt.widgets.Label`，但是这个Label类，不但可以构造普通的标签，也可以构造分割线（Separator），关键取决于你所用的Style。

### 1. 显示文本或图片的Label.
    Label textLabel= new Label(shell, SWT.NONE);
    textLabel.setText("Hello, I am a Label.");

    Label imageLabel = new Label(shell, SWT.BORDER);
    imageLabel.setImage(display.getSystemImage(SWT.ICON_QUESTION));

**[[images/image_swt_label_1.png]]**

**Tips**: 
  1. `一个Label，不能同时显示文本和图片，只能二选一。`
  2. `SWT.BORDER, 是指给Label定义了一个边框（Border）。` 

### 2. 分割线（Separator）
    new Label(shell, SWT.SEPARATOR | SWT.HORIZONTAL);
    new Label(shell, SWT.SEPARATOR | SWT.VERTICAL);

**[[images/image_swt_label_2.png]]**

很简单吧？没错，两点:
  1. `SWT.SEPARATOR`；
  2. `SWT.HORIZONTAL`或`SWT.VERTICAL`，顾名思义，分割线的方向。

### 3. 文本或图片的对齐（Alignment）
Label提供了三种对齐的方式：左对齐（`SWT.LEFT`）,居中对齐（`SWT.CENTER`）和右对齐（`SWT.RIGHT`），默认为左对齐。

设置方法有两种:
  1. 在创建的时候，加到style中，比如：

        Label label = new Label(shell, SWT.CENTER);

  2. 通过调用setAlignment()方法。

        Label label = new Label(shell, SWT.NONE);
        label.setAlignment(SWT.CENTER);

来个完整的例子：


上图：



### 4. 文本自动换行（Wrap）
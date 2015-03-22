标签（Label）一般情况下，就是用来显示一段文字或是图片的控件。在SWT中Label的实现类是`org.eclipse.swt.widgets.Label`，但是这个Label类，不但可以构造普通的标签，也可以构造分割线（Separator），关键取决于你所用的Style。

### 1. 显示文本或图片的Label.
    Label textLabel= new Label(shell, SWT.NONE);
    textLabel.setText("Hello, I am a Label.");

    Label imageLabel = new Label(shell, SWT.BORDER);
    imageLabel.setImage(display.getSystemImage(SWT.ICON_QUESTION));

**[[images/image_swt_label_1.png]]**

## SWT Tutorial

SWT是eclipse中用来开发界面的核心组件。它提供了按钮（Button），文本（Text），标签（Label）等等的基本组件，也拥有很多的布局管理（Layout Management）和事件处理机制（Event Handlers）。

SWT最大的特点是它不但能运行在多种操作系统（Windows， Mac OS及Linux），而且它的实现都是尽可能的应用JNI调用操作系统本地的API，所以生成的界面跟操作系统的风格比较接近。

### 1. Hello World
我们先来一个HelloWolrd看看吧。


    import org.eclipse.swt.widgets.Display;
    import org.eclipse.swt.widgets.Shell;

    public class HelloWorld {
    
    	public static void main(String[] args) {
            Display display = new Display();
            Shell shell = new Shell(display);
	        shell.setText("Hello World");
	        shell.setSize(300, 200);
	        shell.open();
		
	        while(!shell.isDisposed()){
	            if (!display.readAndDispatch()){
		            display.sleep();
		        }
	        }
	        display.dispose();
        }

    }


运行起来的效果如下：

**[[images/image_swt_helloworld.png]]**

我们来简单看一下这个例子，一个窗口，标题为“Hello World”，大小为300x200.
再来看一下代码，总共有两个对象，`Display`和`Shell`。然后对`Shell`进行了几个操作：

        shell.setText("Hello World"); //设置窗口的标题
        shell.setSize(300, 200); //设置窗口的大小
        shell.open();//打开窗口


### 2. Display 和 Shell



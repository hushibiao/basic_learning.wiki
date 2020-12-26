# 界面设计

## extends

子类继承了父类，也就继承了它的 public void method() 方法，达到了代码复用的效果，当父类有我们子类需要用的方法时，我们就不用再去重新打一次，直接可以拿来用。

## implements

声明使用一个或者多个接口。

extends和implements一起使用时，就是既继承了类，又实现了使用多个接口。

## JFrame 窗口

JFrame 用来设计类似于 Windows 系统中窗口形式的界面。JFrame 是 Swing 组件的顶层容器，该类继承了 AWT 的 Frame 类，支持 Swing 体系结构的高级 GUI 属性。

## JPanel 面板

1. JPanel jp=**new** JPanel();    //创建一个JPanel对象
2. JLabel jl=**new** JLabel("这是放在JPanel上的标签");    //创建一个标签
3. JTextField tf = new JTextField();             //声明文本输入框
4. jp.add(jl);    //将标签添加到面板
5. jf.add(jp);    //将面板添加到窗口
6. jf.setVisible(**true**);    //设置窗口可见
7. setResizable；       //窗口大小是否可由用户更改

## BorderLayout（边框布局管理器）

BorderLayout 布局管理器的构造方法如下所示。

- BorderLayout()：创建一个 Border 布局，组件之间没有间隙。
- BorderLayout(int hgap,int vgap)：创建一个 Border 布局，其中 hgap 表示组件之间的横向间隔；vgap 表示组件之间的纵向间隔，单位是像素

## GridLayout（网格布局管理器）

GridLayout 的构造方法如下。

- GridLayout(int rows,int cols)：创建一个指定行（rows）和列（cols）的网格布局。布局中所有组件的大小一样，组件之间没有间隔。
- GridLayout(int rows,int cols,int hgap,int vgap)：创建一个指定行（rows）和列（cols）的网格布局，并且可以指定组件之间横向（hgap）和纵向（vgap）的间隔，单位是像素。

## JButton（按钮组件）

创建JButton对象：JButton btn1=**new** JButton("文本");     

## JTextField（单行文本框组件）

创建文本框：JTextField txtfield1=**new** JTextField();    

## setActionCommand

设置此组件激发的操作事件的命令名称。

## addActionListener

设置对用户动作的监听，在控件上添加动作监听addActionListener，如单击一个按钮，这时加在该按钮上的actionListener就能够获取这一动作，然后执行actionPreform动作，actionPreform要进行的动作自行编写。


IDEA有强大的快捷键，我们可以File->Settings,在Settings搜索框里输入keymap,弹出快捷键列表。     
可以在搜索栏里输入功能，查看其快捷键。也可以鼠标点击右侧的搜索图标，就会弹出一个Find Shoutcut搜索框，输入一个快捷键，就会找到该快捷键对应的功能。
![](https://github.com/sqmax/springboot-project/blob/blog/pic/18.PNG)      

### 在IDEA里查看API文档
方法1： 鼠标放在想要查看稳当的的代码处，Ctrl+Q即可弹出。

方法2：
上面是手动使用快捷键查看，下面设置一下，当鼠标放在所选代码处，可以自动弹出API文档框。
File->Settings->Editor->General，在右侧有Other栏，下面有`Show quick documentation on mouse move`单选框，选中即可。后面还有延时时长，可以自己设置。

### 快捷键文档
Help->Keymap Reference，可以打开一个pdf文档，里面有IDEA快捷键汇总。

下面是本项目中用到的以及我觉得比较常用功能的快捷键。

### 编辑快捷键

|快捷键|功能|
|:-|:-|
|Tab|对选中代码块缩进|
|Shift+Tab|取消缩进|
|Ctrl+/|注释行|
|Ctrl+Shift+/|注释代码块|
|Ctrl+ -|展开代码（比如我们的鼠标停留在一个很长的方法里，按Ctrl和-可以将该方法折叠）|
|Ctrl+ +|折叠代码|
|Ctrl+Shift+ -|折叠所有代码|
|Ctrl+Shift+ +|展开所有代码|
|Ctrl+Alt+Insert|竖向选择代码|

### 查找替换快捷键

|快捷键|功能|
|:-|:-|
|Ctrl+N|根据类名查找类文件|
|Ctrl+F|在当前文件中查找一个字符串|
|Ctrl+Shift+F|全局搜索（此快捷键被windows输入法占用，可以到Edit->find->find in path找到）|
|Ctrl+H|显示当前类的继承关系|
|Ctrl+Shift+Alt+U|以UML图的形式展示一个类的继承关系|
|Ctrl+R|在当前文件里进行文本替换|

### 窗口导航快捷键


|快捷键|功能|
|:-|:-|
|Ctrl+Tab|编辑窗口切换，如果在切换的过程又加按上delete，则是关闭对应选中的窗口|
|Alt+1,2,3...9|显示对应数值的选项卡，其中 1 是 Project 用得最多|
|ESC|将光标从工具窗口进入代码编辑窗口，或退出打开的窗口|

### 光标定位快捷键

|快捷键|功能|
|:-|:-|
|Ctrl+Home|调到文件头|
|Ctrl+End|调到文件尾|
|Ctrl+Shift+Backspace|回到上次修改的地方|
|Ctrl+Alt+左方向键|退回到上一个操作的地方（注意该快捷键被占用）|
|Ctrl+Alt+有方向键|前进到上一个操作的地方（注意该快捷键被占用）|

### 代码自动挡快捷键

|快捷键|功能|
|:-|:-|
|Ctrl+Shift+U|对选中的代码进行大小写轮流替换|
|Ctrl+Shift+T|对当前类生成单元测试类|
|Ctrl+Alt+L|格式化代码，可以对当前文件和整个包目录使用|
|Shift+Enter|开始新的一行，光标所在行下空出一行，光标定位到新行位置|
|Ctrl+Alt+Enter|光标所在行上空出一行，光标定位到新行|
|Ctrl+Enter|智能分行，例如我们要我们输出一个很长的字符串，将其换行时自动加引号|
|Ctrl+Insert|在类中使用可以自动生成的代码（如getter/setter,toString(),构造方法）|
|Ctrl+Shift+T|对选中的代码弹出环绕选项弹出层|
|Ctrl+O|选择可重写的方法|
|Ctrl+I|选择可继承的方法|

### 代码重构快捷键

|快捷键|功能|
|:-|:-|
|Shift+F6|对文件夹/文件/类/方法/变量重构（重命名）|

### 代码追踪快捷键

|快捷键|功能|
|:-|:-|
|Ctrl+B|进入光标所在的方法/变量的接口或定义处，等效于 Ctrl + 左键单击|
|Alt+F7|查找光标所在的 方法 / 变量 / 类 被使用的地方|
|Ctrl + Alt + F7|查找光标所在的 方法 / 变量 / 类 被使用的地方，用弹出框的方式找出来|
|Ctrl+Alt+U|查看一个类的UML图，可以keymap里输入diagram查看相关的快捷键|

### 


|快捷键|功能|
|:-|:-|
|Ctrl+Alt+S|打开IDEA的系统设置|
|Ctrl+Shift+Alt+S|打开当前项目的设置|
|Shift+滚轮前后滚动|当前文件横向滚动|
|Ctrl+`|Color theme,code style theme,key map等的切换|

Win10系统下，Ctrl+Alt+上/下/左/右快捷键都被占用，我们可以改变IDEA的快捷键，本文开头已介绍。但因为window的这些快捷键不常用，我们可以改变winow系统的这些快捷键，来避免冲突。    
解决办法，按Ctrl+Alt+F12,显示如下界面：   
![](https://github.com/sqmax/springboot-project/blob/blog/pic/17.PNG)
点击【选项和支持】，在快【捷键管理器】列表可以看到这些被占用的快捷键，我们可以禁用这些快捷键，也可以重设。
![](https://github.com/sqmax/springboot-project/blob/blog/pic/16.PNG)


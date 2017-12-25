> 触发DOM上的某个事件时，会产生一个事件对象event，这个对象中包含着所有与事件有关的信息。所有浏览器都支持event对象，但支持的方式不同。

普通浏览器支持 event  ，ie 678 支持 window.event，采取兼容性的写法 ：
```
var event = event || window.event;
```

## event 常见属性
| 属性      |    作用 | 
| :-------- |  :--: |
| data  | 返回拖拽对象的URL字符串（dragDrop） |  
| width     |   该窗口或框架的高度 |  
| height     |    该窗口或框架的高度 | 
| pageX  | 光标相对于该网页的水平位置（ie无）以当前文档的左上角为基准点 |  
| pageY     |   光标相对于该网页的垂直位置（ie无） |  
| screenX     |   光标相对于该屏幕的水平位置,以当前屏幕的左上角为基准点 | 
| screenY  | 光标相对于该屏幕的垂直位置） |  
| target    |   该事件被传送到的对象 |  
| type    |   事件的类型 | 
| clientX  | 光标相对于当前可见区域的水平位置(当前窗口的左上角为基准点)  |  
| clientY    |   光标相对于当前可见区域的垂直位置 |  

## 事件
| 事件名      |  说明   | 
| :--------: |  :----- |
| onclick    | 鼠标单击 |  
| ondblclick  |   鼠标双击 |  
| onkeyup    |    按下并释放键盘上的一个键时触发  | 
| onchange   | 文本内容或下拉菜单中的选项发生改变 |  
| onfocus    |   获得焦点，表示文本框等获得鼠标光标 |  
| onblur     |   失去焦点，表示文本框等失去鼠标光标 | 
| onmouseover | 鼠标悬停，即鼠标停留在图片等的上方 |  
| onmousemove | 鼠标每移动一像素，即鼠标在图片等的上方移动 | 
| onmouseout  |   鼠标移出，即离开图片等所在的区域 |  
| onmouseup | 当鼠标弹起 | 
| onmousedown | 当鼠标按下的时候 | 
| onload     |   网页文档加载事件 | 
| onunload   | 关闭网页时  |  
| onsubmit   |  表单提交事件 |
| onreset    |  重置表单时   |
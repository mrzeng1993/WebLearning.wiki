## 访问关系
| 父节点    |  兄弟节点 | 子节点  |  所有子节点  |
| :-------- | :--------| :---- |  :-------- |
| parentNode  | nextSibling (ie 678 认识) |  firstChild   |  childNodes（标准属性，所有节点，包括空格）  |
|      |  nextElementSibling(其他浏览器认识的) |  firstElementChild   |  children（只有元素节点，但ie678会包含注释节点）  |
|       |   previousSibling(同理） | lastChild  |    |
|       |   previousElementSibling | lastElementChild   |    |

## 兼容问题
兄弟节点和子节点的写法一般如下：
```
var div = one.nextElementSibling || one.nextSibling;
div.style.backgroundColor = "red";
var one.firstElementChild || one.firstChild;
```

**必须先写正常浏览器(Element),后写ie678**

## 
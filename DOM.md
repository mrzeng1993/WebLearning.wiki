## 访问关系
| 父节点    |  兄弟节点 | 子节点  |  所有子节点  |
| :-------- | :--------| :---- |  :--------: |
| parentNode  | nextSibling (ie 678 认识) |  firstChild   |  childNodes  |
|      |  nextElementSibling(其他浏览器认识的) |  firstElementChild   |  children  |
|       |   previousSibling(同理） | lastChild  |    |
|       |   previousElementSibling | lastElementChild   |    |

## 兼容问题
兄弟节点的写法一般如下：
```
var div = one.nextElementSibling || one.nextSibling;
div.style.backgroundColor = "red";
```
** 必须先写正常浏览器(Element),后写ie678  **
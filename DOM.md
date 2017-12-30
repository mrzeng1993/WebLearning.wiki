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

## 节点操作
### 访问节点
  `getElementById()`   id 访问节点
  `getElementsByTagName()`    标签访问节点
  `getElementsByClassName()`   类名    有兼容性问题
###  创建节点
` var div = document.creatElement(“li”); `意思就是生成一个新的li标签;
###  插入节点
1. appendChild(); 添加孩子,放到盒子的 最后面。
2. insertBefore(插入的节点，参照节点)
```
demo.insertBefore(test,childrens[0]);
放到了第一个孩子的前面  
  如果第二个参数  为 null  则 默认这新生成的盒子放到最后面。
demo.insertBefore(test,null);
```
### 移除节点
removeChild()    孩子节点
```
var da = document.getElementById("xiongda");
demo.removeChild(da);
```
### 克隆节点
cloneNode();复制节点.括号里面可以跟参数如果里面是` true `,就是深层复制，除了复制本盒子，还复制子节点；如果为 `false` ,就是浅层复制，只复制本节点，不复制子节点。

## 设置节点属性
1. 获取节点属性
getAttribute(属性) ，获取属性。通过这个方法，可以得到某些元素的某些属性。
`alert(demo.getAttribute("title"));`
2. 设置节点属性
setAttribute(“属性”,”值”);比如说，我们想要把一个类名改为demo.
`div.setAttribute(“class”,”demo”);`
3. 删除某个属性
removeAttribute(“属性”); 
`demo.removeAttribute(“title”)` 

## Html基本结构访问方法
文档是 document
  html   body   head    
  document.head     
  document.body 
  document.title  
  没有 document.html  取而代之的是  document.documentElement;



## W3cschool 参考
[HTML DOM Element 对象](http://www.w3school.com.cn/jsref/dom_obj_all.asp)
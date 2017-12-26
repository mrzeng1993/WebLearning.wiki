> js中有一套方便的获取元素尺寸的办法就是offset家族

![offset家族](http://img.hb.aicdn.com/d35ae48b76e53b90f27f75776ce969bd3e3456e8441b-6nRj4a_fw658)
### 1. offsetWidth和 offsetHeight
> 得到对象的宽度和高度
```
offsetWidth =  width  + border  +  padding   
div {  width:220px;  border-left:2px solid red; padding:10px;}
 div.offsetWidth =  220 + 2 + 20
```
**为什么不用 div.style.width?**  因为它只能得到行内的数值，例如：
```
<div class="demo1" style="width: 150px"></div>/*只能读取这个的width*/
<div class="demo1" ></div>
```
而且div.style.width的值带单位：“px”，而offsetWidth只读取数值
### 2. offsetLeft和  offsetTop
返回距离上级盒子（带有定位）左边的位置，如果父级都没有定位则以body 为准，offsetLeft 从父级的padding 开始算    父亲的border 不算
### 3. offsetParent
返回改对象的父级 （带有定位） 不一定是亲的爸爸,和parentNode   有所区别
### 4. offsetTop和 style.top 的区别
1. 最大区别在于  offsetLeft  可以返回没有定位盒子的距离左侧的位置。 而 style.top 不可以  只有定位的盒子 才有 left  top right ；
2. offsetTop 返回的是数字，而 style.top 返回的是字符串，除了数字外还带有单位：px;
3. offsetTop 只读，而 style.top 可读写;
4. 如果没有给 HTML 元素指定过 top 样式，则 style.top 返回的是空字符串;
5. 最重要的区别  style.left 只能得到 行内样式     offsetLeft 随便.

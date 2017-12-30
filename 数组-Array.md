## 1. 新建数组
```
var  arr = [1,3,57];  
 var ar = new Array(); 
```
## 2. 数组常用方法
1. 添加数组

`push()   ★★★★★  后面推进去`,push() 方法可向数组的末尾添加一个或多个元素，并返回新的长度。
`var arr =[1,3,5]   →  arr.push(7)  → 结果变成 :  [1,3,5,7];`

`unshift()    从数组的前面放入`,unshift() 方法可向数组的开头添加一个或更多元素，并返回新的长度.
`var arr = [1,3,5]  →  arr.unshift(0) →  结果变成 [0,1,3,5]`

2. 删除数组内容

`pop()   删除最后一个元素`,返回值是返回最后一个值.
`var  arr = [1,3,5]   →  arr.pop()  →  结果   [1,3]  `

`shift()  删除第一个元素`,shift() 方法用于把数组的第一个元素从其中删除，并返回第一个元素的值.
`var  arr = [1,3,5]   →  arr.shift()  →  结果   [3,5] `

3. 连接两个数组

concat()该方法用于连接两个或多个数组。它不会改变现有的数组，而仅仅会返回被连接数组的一个副本.
```
var aa = [1,3,5];  var bb = [“a”,”b”,”c”];
 aa.concat(bb);     结果：  [1,3,5,“a”,”b”,”c”];
```
 
4. 把数组转换为字符串

join()作用是将数组各个元素是通过指定的分隔符进行连接成为一个字符串。
**语法:**
`arrayObject.join(separator)`,
数组名.join(符号) ,参数 separator 可选。指定要使用的分隔符。如果省略该参数，则使用逗号作为分隔符。
```
var arr = [1,2,3];
console.log(arr.join(“-”))    结果就是：  1-2-3    字符串
```

5. 把字符串转换为数组 

split() 方法用于把一个字符串分割成字符串数组.
**语法:**
 `stringObject.split(separator,howmany)`,
参数 separator 可选。指定要使用的分隔符。如果省略该参数，则使用逗号作为分隔符。howmany 可选。该参数可指定返回的数组的最大长度.
```
join   <=>   split 
```

## W3Cschool 参考
[JavaScript Array 对象](http://www.w3school.com.cn/jsref/jsref_obj_array.asp)
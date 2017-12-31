### 1. 转换为字符串的方法
1. 2+ “”  =  “2”    2+”ab”   =  “2ab”
2. String()    转换为字符串
3. toString（基数）  ;    基数就是进制，例如：`var txt = 10;txt.toString(2)       二进制      1010`
```
 var txt = 12345;
    console.log(typeof (txt+""));
    console.log(typeof String(txt))
    console.log(typeof txt.toString());
    var num = 10;
    console.log(num.toString(2));  //  1010
```
### 2. 获取字符位置方法
   charAt，获取相应位置字符（参数： 字符位置）
   charCodeAt获取相应位置字符unicode编码（参数： 字符位置）
   var txt = “abcedf”;     
   比如，  txt.charAt(4);    索引号一定是从0开始    返回的结果是 d
   我们根据我们输入的 位数 返回相应的 字符 。
   unicode编码  是我们字符的字符的唯一表示 。
### 3. 检测字符串长度
```
<script>
    var txt = "what are you 弄啥咧!好的";
    console.log(txt.length);
    function getStringLength(str) {
        var len = 0; //存储总长度
        var c = 0;  // 存储每一个编码
        for(var i=0;i<str.length;i++){
            c = str.charCodeAt(i);
            //alert(c);
            if(c>=0 && c<=127) {
                len++;// 如果是英文加一个字符
            } else {
                len += 2;// 如果是中文加两个字符
            }
        }
        return len;
    }
    console.log(getStringLength(txt));
</script>
```
### 4. 根据字符返回位置
indexOf(“字符”);
它是从 前面开始数（从左边开始数）， 而且只找第一个， 然后返回改字符的位置， 索引号都是从0开始的。  返回的是个数值。
```
 var txt = “abcdef”;
 alert(txt.indexOf(“d”))      // 结果就是   3
```
如果找不到该字符   返回  -1
### 5. 返回后面起第一个字符的位置
lastIndexOf(参数：索引字符串)  
从后面开始数    同上  
```
var  txt = “abcdef” ;
txt.lastIndexOf(“d”);     // 3   
```
返回的值，还是从 左边开始 数的 索引号 。
### 6. 操作字符串
合并字符串   取字符串 
#### 6.1 concat() 连接字符串
```
var  txt1 = “abc”;
var txt2 = ”123”;
console.log(txt1.concat(txt2));     “abc123”; 
```
#### 6.2  截取部分字符串
1. slice(“取字符串的起始位置”, [结束位置]) ;    []  可选的  ， 起始位置一定要有  结束位置可以省略 ;
2. substr(起始位置,[取的个数]) ;不写取的个数， 默认从起始位置一直取到最后 。取的个数：是指从起始位置开始，往后面数几个。
```
var txt = “abcedf”;
  txt.slice(3) ;    /*从 txt 里面字符的 第 3（索引号）个开始取   结束位置省略， 一直取到最后一个。*/
txt.slice(3,6);/*从第3个开始取，取到第6索引号的位置，还是从左边的第0个开始数。 但是不包括第 6个 。*/
 var txt = “abcdefghijk”;
 txt.substr(3,4); 
  /*从第3个  （d） 开始 数 4个  defg */
```
取最后一个字符，应该写：
`onBtnClick("btn7",div1.substr(div1.length-1,1));`  // 兼容的写法
而不是substr(-1)，ie678 **报错**
**不同点：**
substring 始终会把  小的值作为  起始位置 大的值作为结束位置
  例如：  substring(6,3)   实际中   自动变成  substring(3,6); 
#### 6.3 大小写转换
1. toUpperCase，转换为大写（参数： 无）
2. toLowerCase，转换为小写（参数：无）
'$("txt").value.toUpperCase();'
#### 6.4 网址编码
我们知道一个网址 自己的网址，不同页面也有自己id网址，我们经常会做一些，把网址送入到后台。但是后台再处理的 不认识比如：换行啊等特殊符号的：？
var url =  “http://www.itast.cn?name=cz”  
所以我们要实现编码，然后再传到后台。
1. encodeURIComponent() 函数可把字符串作为 URI 组件进行编码
2. decodeURIComponent() 函数可把字符串作为 URI 组件进行解码



## 参考
[MDN String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String#Escape_notation)
[W3Cschool JavaScript String 对象](http://www.w3school.com.cn/jsref/jsref_obj_string.asp)
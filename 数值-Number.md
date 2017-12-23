## 转换成数值型
1. 利用 -  *  / 都可以转换 
2.  利用Number( ) 

数值的前面带 0 表示八进制
```
Var num = 020;   
  0*80+2*81  = 16 
```
数值的前面带  0x  表示 十六进制 
```
var result = 0xb;   11 
```
## ParseInt() 和 parseFloat() 
ParseInt()取整数；
parseFloat()取小数；
parseInt(值, 进制);
```
parseInt(110,2) 
 表示2进制        吧10 这个2进制转换为 10进制   
 0*20+1*21  + 1*22   =  6 
```
# DUI开发文档 / 外部调用
## 编译
- JS文件中可使用`DUI.output(duiStr)`来编译DUI字符串，`duiStr`为DUI代码，返回编译完成的JS代码字符串，使用eval即可调用  
- 也可使用`DUI.outputFromFile(duiPath)`来编译DUI文件，`duiPath`为DUI文件的目录，DUI文件后缀为`.dui`，此函数返回编译完成的JS代码字符串，使用eval即可调用
## 包调用
DUI编译后的JS代码都被封装成function，其function名称即为包名，function的参数从第二个开始都是包参数(若包无参数则function只有一个参数，按照function的执行格式书写即可
## 访问全局变量
DUI编译后的function中的第一个参数的类型为function，其参数只有一个，类型为`Object`，直接调用其中的属性即可访问DUI文件中的全局变量
## 例子
(...表示省略)
```css
[package myDUI str]
[android.widget]
text as TextView{
  text:str;
  ...
}
```
```javascript
eval(DUI.outputFromFile("xxx.dui"));
myDUI(function(dui){
  print(dui.text.getText());
},"Hello world!")
```
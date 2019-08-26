# DUI开发文档 / DUI导入
## 简介
DUI支持你导入其他DUI文件并编译
## 结构
```css
[import path]
```
其中`path`是DUI文件相对路径，此语句一般放在所有块之上
## 注意
- 导入的DUI可以没有`[package xxx]`包的声明语句
- 导入的DUI中的插值对于导入它的DUI文件无效
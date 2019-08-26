# DUI开发文档 / JavaScript
## 简介
DUI允许你在DUI文件中写JS代码
## 声明JS代码
### 结构
```css
[javascript:js]

```
或者
```css
[javascript:
js
]
```
其中`js`是JS代码(其中的`javascript`可简写为`js`)
### 提醒
- 此语句只能放在所有块之上或之下，在块之上表示编译后其代码会保留在最上面，之下表示保留到最下面
- JS每句用分号隔开
## 导入JS代码
### 结构
```css
[javascript src path]
```
其中`path`是JS文件对于DUI文件的相对路径(其中的`javascript`可简写为`js`)
### 提醒
- 此语句一般放在所有块之上，并且编译时此导入的JS代码会保留在最上面
- JS每句用分号隔开
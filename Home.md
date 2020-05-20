使用教程
==============================

## 安装

### 1.下载模块

下载 easy-websocket-npm 的[最新版本](https://github.com/mingyangya/easy-websocket-npm/releases)。

或者使用 `npm` 安装：

```
npm install easy-websocket-npm
```

然后复制 `dist/easy-websocket-npm.js` 到自己的项目中。

### 2.引入模块

(1) 如果未使用 AMD/CMD 规范，可直接在 HTML 中引入 easy-websocket-npm 模块。

```html
<head>
  <script src="path/to/easy-websocket-npm.js"></script>
  <script>
    var easyWebSocket = new EasyWebSocket();
  </script>
</head>
```

(2) 如果使用了 AMD/CMD 规范，可在 module 内使用 `require()` 引入模块：

```javascript
var EasyWebSocket = require('path/to/easy-websocket-npm.js');
var easyWebSocket = new EasyWebSocket();
```

## 使用方法

### 初始化 & 配置

引入后, 需要手动初始化 EasyWebSocket：

```javascript
var easyWebSocket = new EasyWebSocket(option);
```

`option` 是一个选填的 object 对象，具体配置定义请参阅 [公共属性及方法](./公共属性及方法.md)。

### 建立websocket的链接

```javascript
easyWebSocket.connect();
```


### 发送消息

支持消息格式为 字符串以及对象、数组。

```javascript
easyWebSocket.sendMessage("发送消息！");
```
### 接受消息

```javascript
easyWebSocket.onMessage=(event)=>{
    console.log("接受到的消息",event.data)
};
```

### 其他方法

支持以下 XXX 方法：

```javascript
// 待扩展
```

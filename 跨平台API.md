# 跨平台API框架

    当前的框架中将直接支持Cordova，普通浏览器和Wechat三种最终的运行平台

## 框架原理

    框架使用React的Context来提供全局的平台相关方法支持，不同的平台将使用不同的顶层控件，与这块功能相关的代码在config.js中

## 相关的控件

* controls/provider/CordovaProvider

* controls/provider/WechatProvider

## 相关的数据结构

* Position

```javascript
{
    longitude:Number,
    latetude:Number, 
}
```

* File
```javascript
{
    file:Blob,
    name:String,
}
```

## 框架当前支持的跨平台函数

### getPosition:Position

    获取当前的位置信息

### getPicture:File

    当用设备获取图片

### getCurrentAddress:String

    返回当前位置的文字描述地址

### scanBarcode:String

    调用二维码扫描功能，返回扫描的结果 

## 微信的配置

    对于微信需要提供一个签名的服务器，需要在project.json中进行定义，如果project.json中没有定义wechat的配置段，那么系统将不会支持微信的API

```javascript
{
    "sessionKey": "test",
    "serverPath":"http://bpmtest.trinasolar.com/yigo",
    "wechat": {
        "signurl": "http://localhost:3001/wechatsign/com.bokesoft.test"
    },
    "appName": "yesdemo"
}
```
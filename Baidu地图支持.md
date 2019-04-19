# 配置

    如果需要支持Baidu地图，则需要在project.json中配置baidumap段，且其中必须配置ak这个属性，
    这个属性对应的是百度地图的Ak.

```javascript
{
    "sessionKey": "test",
    "serverPath":"http://bpmtest.trinasolar.com/yigo",
    "wechat": {
        "signurl": "http://localhost:3001/wechatsign/com.bokesoft.test"
    },
    "baidumap": {
        "ak": "fSDn0wEEkKVVunWlh1GqyMoU"
    },
    "appName": "yesdemo"
}
```
[baidu地图ak申请](http://lbsyun.baidu.com/apiconsole/key)

## 控件

### MapText

    以地图的方式渲染一个文本控件，控件中的文本支持两种模式，一种是gps内容是经纬度中间以逗号隔开，一种是地址文本描述

#### 属性

* zoomLevel

    地图的放大等级，数值对应的意思请参考百度地图

* valueType

    gps-对应经纬度数据，address-对应地址文本

## 数据对象

* Point

```javascript
{
    lng:Number,
    lat:Number,
}
```

## 全局函数

* getBaiduMapAk:String

    返回系统百度地图的key

* getPositionString(pos:Point):String

    获取pos对应的坐标的地址文本描述

* getPoint(address:String, city:String):Point

    根据给定的地址文本获取坐标值

## 调动全局函数的方法

    就是React使用Context的过程，只需要在控件中定义contextTypes,并且在其中申明需要使用的函数，
    就可以在控件代码作用域内，使用this.context.XXX来使用申明的函数,具体可以看到MapText控件的实现代码
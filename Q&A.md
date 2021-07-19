### 为什么npm install执行失败
    1. npm请安装推荐版本(6.9.0)
    2. 请不要使用公司网络

### 打包为什么失败
    1. 上传的压缩包中不要包含压缩文件
    2. 看看插件选择是否完成，一些插件是必须填写参数的
    3. 查看失败的日志

### 80端口被占用怎么办
>修改全局变量[process.env.PORT](https://blog.csdn.net/u012971339/article/details/81876165)

### 服务器访问出现Cross-Domain的错误
>由于我们访问的页面是在本地的，但是业务服务器都部署在外网，必然会发生跨域请求，所以要求服务器必须支持跨域请求.
>可以参考[这里](https://blog.csdn.net/jek123456/article/details/78489210)

> 正式的服务器不需要支持跨域

### 是否支持动态修改服务器地址
>当前是可以修改服务器地址的，但是现在系统还没有绑定服务器地址改动的事件，所以在修改服务器地址之后，是无法自动刷新界面的
>另外修改服务器地址之后也无法保存改动。
```javascript
import { injectServer } from 'yes-core'
...
injectServer(serverPath);
```
### 开发时候登录报未登录错误
> 新版本的chrome增加了对cookie,SameSite属性的限制，需要调整Chrome的默认设置

1. 在chrome的地址栏输入chrome://flags
2. 在搜索栏输入SameSite
3. "SameSite by default cookies"和"Cookies without SameSite must be secure"设置成disabled

> 如果chrome版本高于91，则还需要按照下面链接上的方式来处理

 [chrome91](https://gadzan.com/chrome-edge-91hou)

### 如何更新依赖库
> 在项目目录下执行npm update yes-core yes-intf yes-comp-react-native-web
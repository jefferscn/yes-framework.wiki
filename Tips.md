当前版本下的一些功能的实现
===========================================================

    由于当前版本还没有完善，所以有一些功能只能通过编码的方式来实现，这篇文档将会描述一些使用上的技巧。

* 如何引入图标

  [[Import Icon]]
* 如何制作Tabs类型的导航

  [[导航]]
* 如何扩展系统的函数

  [[系统函数扩展]]
* 如何自定义初始的页面

  [[动态初始页]]
* 如何支持第三方的单点登录

  [[认证模块开发]]
* 如何替换默认控件实现

  调用ControlMappings.defaultControlMapping.reg方法
  ```javascript
  import { ControlMappings, Switch } from 'yes-platform';
  ControlMappings.defaultControlMapping.reg('checkbox', Switch);
  ```
* 如何向表单传入参数

  [[FormPara]]

* 如何混合外部数据

    对于外部数据源的引入，其实在使用上和一般的React控件开发一样，可以使用flux,Redux,Mobx作为数据的载体。

* 如何配置附件功能

  [[附件]]

* 如何扩展控件

  [[控件开发]]

* 如何扩展模版

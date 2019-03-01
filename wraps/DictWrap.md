# DictWrap
    这个是用于包装字典控件的高阶函数
## 使用方法
    假设A是一个字典的渲染控件，则我们使用DictWrap将渲染控件A与YIGO的单据关联起来

```javascript
import { DictWrap as dictWrap } from 'yes';
...

export default dictWrap(A);
```
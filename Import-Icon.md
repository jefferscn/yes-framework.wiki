# 如何引入图标
  不建议直接引入icon文件形式的图标，建议使用svg或者font形式的向量字体库
* 从已经默认引入的字体库中直接使用图标
  当前系统中已经默认引入了AwesomeFontIcon图标库，使用方式如下
```javascript
import AwesomeFontIcon from 'react-native-vector-icons/FontAwesome';
...
<AwesomeFontIcon style={{ color: '#FF9500', fontSize: 29 }} name="send" />
```
* 使用iconfont
  iconfont是阿里巴巴提供的一个共享图标的网站，通过这个网站可以上传使用打包图标库

  1. iconfont中建立项目被添加需要的图标
  2. 使用项目的导出功能，可以得到一个包含各种字体格式文件的压缩包
  3. 需要产生一个json文件，其中的内容是字体库中每个图标的名称和Unicode对应的整数的对应表,形状如下
    ```json
    {
        "icon-COAApplicationV_flow": 59392,
        "icon-B_TS_CellDETALL_flow": 59393,
        "icon-DealerActivityFees_flow": 59394,
        "icon-OutgoingReceipt_flow": 59395,
        "icon-STDContrTMPL_flow": 59396
    }
    ```
  4. 需要调用如下一段代码
    ```javascript 
    import createIconSet from 'react-native-vector-icons/lib/create-icon-set';
    import glyphMap from './iconfont.json';
    import iconfont from './iconfont.ttf';

    function injectFont(font, fontName) {
        const reactNativeVectorIconsRequiredStyles = `@font-face { src:url(${font});font-family: ${fontName}; }`;
        // create stylesheet
        const style = document.createElement('style');
        style.type = 'text/css';
        if (style.styleSheet) {
            style.styleSheet.cssText = reactNativeVectorIconsRequiredStyles;
        } else {
            style.appendChild(document.createTextNode(reactNativeVectorIconsRequiredStyles));
        }
        // inject stylesheet
        document.head.appendChild(style);
    }
    injectFont(iconfont, 'iconfont');
    const iconSet = createIconSet(glyphMap, 'iconfont', 'iconfont.ttf');

    export default iconSet;
    ```

      这里import的json文件就是3中提到的那个文件，ttf文件则是iconfont下载的压缩包中包含的ttf文件

  5.在代码中引用
    ```javascript
        import Icon from '../font/IconFont';//这里就是上面4步骤中的那个文件
        ...
        <Icon name="icon-STDContrTMPL_flow" size={20} color={'#FFFFFF'} />
    ```
* 使用svg
    ```javascript
    import todoImg from '../img/myTodo.svg';
    ...
    <img alt="" style={{ height: 30 }} src={todoImg} />
    ```
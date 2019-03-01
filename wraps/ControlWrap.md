# ControlWrap
    这是不同控件的包装函数，用于文本，按钮等没有特别数据结构的控件
## 使用方法
```javascript 
import React, { PureComponent } from 'react';
import { ControlWrap as controlWrap } from 'yes';
import { Text, View } from 'react-native';

class ShortName extends PureComponent {
    calcText() {
        if (!this.props.displayValue) {
            return '';
        }
        let txt = this.props.displayValue.split(' ')[0];
        return txt;
    }

    render() {
        return (<View style={this.props.layoutStyles}>
            <Text style={this.props.textStyles}>{this.calcText()}</Text>
        </View>);
    }
}

export default controlWrap(ShortName);
```
当然如果开发环境支持ES6的Decorators也可以这样写
```javascript 
import React, { PureComponent } from 'react';
import { ControlWrap as controlWrap } from 'yes';
import { Text, View } from 'react-native';

@controlWrap
class ShortName extends PureComponent {
    calcText() {
        if (!this.props.displayValue) {
            return '';
        }
        let txt = this.props.displayValue.split(' ')[0];
        return txt;
    }

    render() {
        return (<View style={this.props.layoutStyles}>
            <Text style={this.props.textStyles}>{this.calcText()}</Text>
        </View>);
    }
}

export default ShortName;
```

## 接口

```javascript
return (<BaseComponent
    {...comp && comp.metaObj}
    // disabled={!this.state.enable}
    // visible={!!this.state.visible}
    disabled={!state.get('enable')}
    visible={state.get('visible')}
    isVirtual={!!state.get('isVirtual')}
    textLoading={this.state.textLoading}
    controlState={state}
    onChange={this.onChange}
    onClick={this.onClick}
    caption={caption}
    displayValue={this.state.displayValue}
    placeholder={this.formatMessage('Please input ') + caption}
    onChangePopupState={this.onChangePopupState}
    modalVisible={this.state.modalVisible}
    {...otherProps}
```
### 表单的传入参数
    当前对于表单参数的处理是无法继承设计器中配置的，所以需要单独处理，现在给出了一个建议的方案，
### FormPara目录
    这个目录下已经存在了一个框架，开发人员可以直接使用，现在分成了en-US.json和zh-CN.json，这是针对不同语种进行配置，这两个文件中的内容是和结构是一样的，单据的参数可以写在当前单据的key属性下的paras里面，下面的例子中就为B_LeaveApplication这张单据增加了一个属性WorkflowTypeDtlID


```javascript
{
    "B_LeaveApplication": {
        "paras": {
            "WorkflowTypeDtlID": 4361395
        },
        "title": "Leave Application" 
    }
}
```
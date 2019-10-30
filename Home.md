**`知识点：`**

**1.sort 排序**

```
datas.sort((a, b) => {
	return a.operationDate > b.operationDate ? 1 : -1
 })
```

**2.数组删除元素**

```
（1.）for (let item of arr) {
            if (item) {
                buffer.registerZoneCodes.push(item)
            }
        }
（2.）arr.splice(1)//只有一个参数，删除0-1的元素；
     arr.splice(0，1)//有两个参数，返回从第0个下标开始，长度为1的元素
```

**3.数组中包含某个元素**

```
arr.includes("1")
arr.some(v => v==1)
```

**4.查询数组中特定条件的值**

```
arr.find(v => v.index === 1) ? () : ()
数组对象，三目运算
```

**5.字符串取中间一段**

```
stringObject.substr(start,length)
```

```
扩充：splice     arr.slice(start,end)
```

```
字符串分割为数组：
"2:3:4:5".split(":")	//将返回["2", "3", "4", "5"]
```

**6.对象赋值**

```
let data = { ...this.state.select, [this.state.getParams.current]: val }
```

**7.div内设置scroll**

```
overflow-y: auto; css样式
```

**8.左侧导航栏权限**

```
for (let i = 0; i < leftNavList.length; i++) {
            leftNavList[i].flag = "false"
            for (let j = 0; j < testData.length; j++) {
                if (leftNavList[i].label === testData[j].powerName && testData[j].flag != "false") {
                    leftNavList[i].flag = "true"
                    let data = List[i]
                    NavList.push(data)
                    if (leftNavList[i].sub && testData[j].children) {
                        let item = []
                        for (let m = 0; m < leftNavList[i].sub.length; m++) {
                            leftNavList[i].sub[m].flag = "false"
                            for (let n = 0; n < testData[j].children.length; n++) {
                                if (leftNavList[i].sub[m].label === testData[j].children[n].powerName && testData[j].children[n].flag != "false") {
                                    leftNavList[i].sub[m].flag = "true"
                                    item.push(leftNavList[i].sub[m])
                                }
                            }
                        }
                        NavList[NavList.length - 1]["sub"] = item
                    }
                }
            }
        }
```

**9.react setState数据类型双层**

```
state:{
    buffer:{
    	id:""
    },
    params:{
   	 	id:""
    }
}


onUpdata = (val, key, value) => {
        this.setState(
            prev => ({ ...prev, [val]: { ...prev[val], [key]: value } }),
            () => {
                console.log("params---", this.state)
            }
        )
    }
    
    
    

this.setState(state=>({[name]:{...state[name],[key]:value}}))

```

**10.添加数据至浏览器库**

```
localStorage：永久存储
sessionStorage:临时会话存储
IE8以上


window.localStorage.setItem("area",JSON.stringify([{id:"abc",name:"aaaa"}]))//上传的数据转译成字符串格式
window.localStorage.getItem("area")//拿到的是字符串类型
JSON.parse(window.localStorage.getItem("area"))//将字符串转译成数组格式
```

![1568176054607](C:\Users\dev001\AppData\Roaming\Typora\typora-user-images\1568176054607.png)

**11.向数组子级对象中添加元素**

```
treeNode.children = res.data.map(v => ({ id: v.id}))
```

**12.对象map，对象数据与原数组结合**

```
res.data={
"44010000":"1",
"44040000":"2"
}
map=[
{code:"44000100",alert:"0",orShow:"N"}
]


let NewName=[]
Object.keys(res.data).map(item => {
  NewName = NewName.map((v, i) => {
   let shu = v
    if (shu.code === item) {
         shu = { ...v, alert: res.data[item], orShow: "Y" }
      }
      return shu
       })
})
```

**13.react中url规范化管理**

```
import { get, post } from "@/utils/axios"

export function apiGetUserInfo(params) {//params为页面调用方法时传入的参数
    const url = "https://cnodejs.org/api/v1/topics"//接口地址
    const defaultParams = {//给定的默认参数，最好给注释及是否必要
        ableStatus: "",
        currPage: 1,
        fuzzyWord: "",
        levelCode: "",
        machineStatus: "",
        orgCode: "",
        pageSize: 10,
        zoneCode: "00000000"
    }
    return get(url, { ...params })
}

export function apiUpdateInfo() {}




使用：
componentDidMount() {
   apiGetUserInfo()
   .then(res => {
      console.log("获取机器数据", res)
   })
   .catch(err => {
      console.log("获取机器数据 错误", err)
   })
}

```

**14.字体仅一行，超出部分，缩略显示**

```
overflow: hidden;
white-space: nowrap;
text-overflow: ellipsis;
```

**15.web端一键启动exe应用**

<https://blog.csdn.net/h4329201/article/details/78929109>

**16.react下循环渲染背景图时**

 考虑这种写法

```
var images = [
	`url(${require("./images/lss.png")}) no-repeat`,
	`url(${require("./images/lines.png")})no-repeat`
]


`url(${require("./images/lines.png")}) no-repeat`
```



**17.数组去重**

*ES6 新增了 [Set](http://es6.ruanyifeng.com/#docs/set-map) 这一数据结构，类似于数组，但 **Set 的成员具有唯一性***

```
distinct = a => {
  //单数组去重
  return Array.from(new Set([...a]))
}
distinct = (a,b) => {
  //数组合并去重
  return Array.from(new Set([...a,...b]))
}
```

**18. antd-table分页多页多选删除**

```
state={
    select: [], //页数-多选
    delArr: [], //处理后id删除数组
    dataList: [], //页数-当前页数据
    aloneId: "", //单个删除Id
    aloneDelete: false, //单个删除提示框
    allDelete: false, //多个删除提示框
}

//删除-多选-start

    //01table多选
    onSelectChange = val => {
        this.state.delArr = []
        let datas = { ...this.state.select, [this.state.current]: val }
        this.setState(
            {
                select: datas,
                selectedRowKeys: val
            },
            () => {
                this.delArr(this.state.select)
            }
        )
        console.log("selectedRowKeys----datas: ", datas)
    }
    //02对每页-多选，匹配ID
    delArr = val => {
        console.log("delArr----------", this.state.dataList)
        for (let i in val) {
            for (let j = 0; j < val[i].length; j++) {
                this.state.delArr.push({ id: this.state.dataList[i][val[i][j]].id })
            }
        }
        console.log("1111111111", this.state.delArr)
    }
    //03删除-点击事件
    allDelete = () => {
        if (this.state.selectedRowKeys.length < 1) {
            message.warning("至少选择一条数据")
            return
        }
        this.setState({ allDelete: true })
    }
    allDeleteOk = () => {
        deletes("/api-cy/aio-manage/user/deleteUsers", this.state.delArr).then(res => {
            this.setState({ allDelete: false })
            if (res.code != 200000) {
                message.error("操作失败")
            } else {
                this.accountDataList()
            }
        })
    }
    allDeleteCancel = () => {
        this.setState({ allDelete: false })
    }
    //删除-多选-end
    
    //获取数据时，涉及操作
post("/api-cy/aio-manage/user/getUserList", param)
    .then(res => {
    if (res.code === 200000) {
    let datalist = { ...this.state.dataList, [res.data.pageIndex]: res.data.list }
    this.setState(
       {
          accountData: res.data.list,
          current: res.data.pageIndex,
          total: res.data.total,
          dataList: datalist,
          selectedRowKeys: this.state.select[res.data.pageIndex] ? this.state.select[res.data.pageIndex] : []
                        },
          () => {
                  console.log("res.data.list-account", this.state.accountData)
          }
          )
          } else if (res.code === 200010) {
                    this.setState({ accountData: [], current: 1, total: 0 })
                } else if (res.code > 200999) {
                    message.error(res.msg)
                }
            })
            .catch(err => {
                this.setState({ accountData: [], current: 1, total: 0 })
            })
            .finally(() => {
                this.setState({ fetchLoading: false })
            })
```

**19.标准时间转显示年月日时分秒**

```
val=2019-09-07T08:47:52.000+0000

let date = new Date(+new Date(val) + 8 * 3600 * 1000)
            .toISOString()
            .replace(/T/g, " ")
            .replace(/\.[\d]{3}Z/, "")
```

**20.正则校验11位手机号**

```
//11位电话
export const telPhone = val => {
    const reg = /^1(3|4|5|6|7|8|9)\d{9}$/
    if (reg.test(val) === false) {
        return false
    } else {
        return true
    }
}
```

**21.块元素垂直居中**

```
	display: flex;
    align-items: center;//上下
    justify-content: center;//水平
```

**22.animation动画属性**

```
animation: rotate-animation 7s linear infinite;/*动画循环*/
animation-iteration-count: 1; /*动画只执行一次*/
animation-fill-mode: forwards; /*让动画停留在最后一帧 */
```

**23.多层级嵌套，条件树渲染**

```
paramsData = val => {
        let data = []
        for (let index = 0; index < val.length; index++) {
            const element = val[index]
            if (element["child"]) {
                if (element.flag === "Y") {
                    this.state.parentData.push(element.id)
                } else {
                    //多级父级 ×
                    this.setState({ parentData: [] })
                }
                let children = this.paramsData(element["child"])
                data.push({
                    ...element,
                    key: index,
                    children: children
                })
            } else {
                if (element.flag === "Y") {
                    this.state.parentData.push(element.id)
                } else {
                    //多级父级 ×
                    this.setState({ parentData: [] })
                }
                data.push({
                    ...element,
                    key: index
                })
            }
        }
        return data
    }
```

**24.禁止浏览器后退**

```
//禁止浏览器后退
        window.history.pushState("a", null)

        window.addEventListener("popstate", function() {
            window.history.pushState("a", null)
        })
```

**25.Input输入框焦点事件**

```
onBlur:当输入框失去焦点后 

onFocus:当输入框获得焦点后
jq用法：

focus();获取焦点

blur();失去焦点

focus，blur 直接绑定对象；

$( '#demo' ).focus();

或  $( '#demo' ).focus( function(){

//失去焦点时执行的函数
} )

$( '#demo' ).blur();

或 $( '#demo' ).blur( function(){
//失去焦点时执行的函数

} )或

$(document).on("blur","",function(){

//失去焦点时执行的函数

})
```

**26.处理后台传入的map型对象数据**

```
 Object.keys(obj).forEach(function(key) {
    arr.push({ key01: key, key02: obj[key] })
})
```

**27.react高阶组件用法**

```
/**
 * 按钮权限公共组件
 */
主
import React, { Component } from "react"
import { connect } from "react-redux"
import indexs from "@/index.css"
class Btnspower extends Component {
    render() {
        const { name, onClick, children } = this.props
        const clickable = this.props[name]
        return (
            <span className={clickable ? null : indexs.noclick} onClick={clickable ? 					onClick : null}>
                {children}
            </span>
        )
    }
}
function mapStateToProps(state) {
    return { ...state.btnAll }
}

export default connect(mapStateToProps)(Btnspower)
```

其他页调用

```
<Btnspower name="a" onClick={b}>
 <span>12112</span>
</Btnspower>
```

**28.时间戳与时间相互转换**

```
001.第一种方法
1571970164000->时间戳number
moment(1571970164000).format("YYYY-MM-DD hh:mm:ss")
==》2019-10-25 10:22:44


002.第二种方法
(new Date()).valueOf() 时间-》时间戳
new Date().getTime()

new Date(时间戳) 时间戳-》时间（标准时间）

new Date()
Fri Oct 25 2019 14:13:06 GMT+0800 (中国标准时间)
new Date().getTime()
1571983993334
new Date(1571983993334)
Fri Oct 25 2019 14:13:13 GMT+0800 (中国标准时间)
new Date(1571983993334)
Fri Oct 25 2019 14:13:13 GMT+0800 (中国标准时间)
```

```
标准时间-》时分秒

            var date = new Date(date)
            var year = date.getFullYear(); 
            var month = date.getMonth() + 1; 
            var day = date.getDate(); 
            var hour = date.getHours(); 
            var minute = date.getMinutes(); 
            var second = date.getSeconds();
```

**29.数组生成**

![1572233580510](C:\Users\dev001\AppData\Roaming\Typora\typora-user-images\1572233580510.png)

```
Arry(5).fill(0)
```

**30.******正则****

> **001.取字符串中数字**

```
let s="wws34dsww"
s.replace(/[^0-9]/gi, "")=34
```

> **002.验证非特殊字符**

```
/[0-9a-z\u4E00-\u9FA5]/ ->数字\英文\汉字
```

**31.em\vh\rem\vw单位区别**

```
1.em

在做手机端的时候经常会用到的做字体的尺寸单位

说白了 em就相当于“倍”，比如设置当前的div的字体大小为1.5em，则当前的div的字体大小为：当前div继承的字体大小*1.5

但是当div进行嵌套的时候，em始终是按照当前div继承的字体大小来缩放，参照后面的例子。

2.rem

这里的r就是root的意思，意思是相对于根节点来进行缩放，当有嵌套关系的时候，嵌套关系的元素的字体大小始终按照根节点的字体大小进行缩放。

参照后面给的demo

3.vh

vh就是当前屏幕可见高度的1%，也就是说

height:100vh == height:100%;

但是有个好处是当元素没有内容时候，设置height:100%该元素不会被撑开，

但是设置height:100vh，该元素会被撑开屏幕高度一致。

4.vw

vw就是当前屏幕宽度的1%

补充一句，当设置width:100%，被设置元素的宽度是按照父元素的宽度来设置，

但是100vw是相对于屏幕可见宽度来设置的，所以会出现50vw 比50%大的情况
```

**32.ANTD Carousel走马灯**

```
淡入淡出效果：
<Carousel effect="fade" autoplay speed="1100"></Carousel>
```

api参数地址大全：
https://github.com/akiran/react-slick/blob/master/src/default-props.js

**33.react路由重定向**

```
<Switch>
	<Route path="/333" component={333} />
	<Route path="/123" component={123} />
	<Redirect to="/123" />
</Switch>
重定向：进入该页面找不到跳转的路由路径，则重定向到指定路径

```

**34.路由跳转中history使用**

```
this.props.history.goBack() 返回上级页面
this.props.history.push('路由地址') 可回到上一级
this.props.history.replace('路由地址') 回不到上一级，页面替换
```



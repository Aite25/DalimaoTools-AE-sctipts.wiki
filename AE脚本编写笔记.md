官方文档 [docs.aenhancers.com](https://ae-scripting.docsforadobe.dev/)

效果表 [https://ae-scripting.docsforadobe.dev/matchnames/effects/firstparty/](https://ae-scripting.docsforadobe.dev/matchnames/effects/firstparty/)

UI文档 [https://extendscript.docsforadobe.dev/user-interface-tools/resource-specifications.html#using-resource-strings](https://extendscript.docsforadobe.dev/user-interface-tools/resource-specifications.html#using-resource-strings)

UI生成 [https://scriptui.joonas.me/](https://scriptui.joonas.me/)

ctrl + shift + p 运行

ctrl + r 重复上次的运行

常用变量

```jsx
var thisComp = app.project.activeItem;
var secP = thisComp.selectedProperties;
var secL = thisComp.selectedLayers;
```

遍历选择层

```jsx
var thisComp = app.project.activeItem;
var secL = thisComp.selectedLayers; // 选择层
for(var i=0;i<secL.length;i++)
{
    secL[i]
}
```

遍历选择属性

```jsx
var thisComp = app.project.activeItem;
var secP = thisComp.selectedProperties;
for(var i=0;i<secP.length;i++)
{
    secP[i]
}
```

打印选择的属性

```jsx
function printSecP(){
    var secP = thisComp.selectedProperties;
    var str = '';
    for(var i=0;i<secP.length;i++)
    {
        str += secP[i].name + '\n';
    }
    alert(str);
}
printSecP();
```

改debug文件

// app.project.activeItem.selectedLayers[0].selectedProperties.valueAtTime(a[0].keyTime(2),0);//值

// app.project.activeItem.selectedLayers[0].selectedProperties.keyTime(2)*30; //时间

// app.project.activeItem.selectedLayers[0].selectedProperties; //图层

属性.expression = “”

`layer.Effects.addProperty("ADBE Slider Control")`

`layer.Effects.property("ADBE Slider Control").property(1).setValue(100);`

`app.project.activeItem.layer(na).selected = true`

RegExpObject.test(string) 如果字符串 string 中含有与 RegExpObject 匹配的文本，则返回 true，否则返回 false。

`currentLayer.selected = /^图层 *(\d+)?$/.test(currentLayer.name)`

```jsx
var reg = new RegExp("^"+na+".*(\d+)*$","g");
```

`curProperty.parentProperty.matchName`可以寻找路径

`("ADBE Effect Parade")`效果面板

从数组 fruit 创建一个数组迭代对象， 该对象包含了数组的键：

```jsx
var fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits.keys();
```

读取对象长度

`Object.keys(obj).length`

检测数组

`arr instanceof Array`

检测obj or number

`typeof properties[i].value == 'object'`

`typeof properties[i].value == 'number'`

得到maker的总数

`app.project.activeItem.markerProperty.numKeys`

obj打印机 - 多列

```jsx
function objprint_mul (obj){
    var _str = '';
    var _count = 0;
    var _n = ';\t\t';
    for(var i in obj){
        _count%4 == 0 ? _n = ';\n':_n = ';\t\t';
        _str += _count + ' ';
        _str += i + '\t';
        try{_str += obj[i] + _n;}catch(e){
            try{_str += '*' +  typeof obj[i] + '*'+ _n;}catch(e){_str += _n;}
        }
        _count += 1;
    }
    alert(_str);
}
```

obj打印机 - 单列

```jsx
function objprint (obj){
    var _str = '';
    var _count = 0;
    var _n = ';\n';
    for(var i in obj){
        _str += _count + ' ';
        _str += i + '\t';
        try{_str += obj[i] + _n;}catch(e){
            try{_str += '*' +  typeof obj[i] + '*'+ _n;}catch(e){_str += _n;}
        }
        _count += 1;
    }
    alert(_str);
}
```

检测是否有值 以及 维度

```jsx
for(var i=0 ; i<props.length ; i++ ){
    if(props[i].canSetExpression){
        var _width = 0;
        try{
            if(typeof props[i].value == 'number'){_width = 1;}
            else{_width = props[i].value.length;}
        }catch(e){_width = 0;}
    }
}
```

`prop.setValueAtTime(time,prop.value);`

---

删帧

```jsx
var knum = prop.numKeys;
		for(var i=1;i<knum+1;i++){
		    prop.removeKey(1);
		}
```

// 图层起始点

`thisComp.selectedLayers[0].inPoint;`

// 图层源时间0点

`thisComp.selectedLayers[0].startTime;`

// 合成帧率

`app.project.activeItem.frameRate`

// 合成帧持续时间

`app.project.activeItem.frameDuration`

// 模拟[的功能

```jsx
var thisComp = app.project.activeItem;
var secL = thisComp.selectedLayers; // 选择层
secL[0].startTime = secL[0].startTime + thisComp.time - secL[0].inPoint;
```

[事件监听](https://www.notion.so/5111b309dc1646c7b80acc044acdf86d)

通过属性找图层

```jsx
var secP = thisComp.selectedProperties[1];
secP.propertyGroup(secP.propertyDepth);
```

空字符串和空数组等于0，空对象不等于0

空字符串也等于空数组，因为字符串是一种特殊的数组

undefined等于null 但它们都不等于0

非整数取两位小数

`if(newa%1 !=0){newa = newa.toFixed(2)}`

```jsx
function linear(a,b,c,d,e){
    var newa = (a-b)*(e-d)/(c-b)+d;
    if(newa>e){newa = e};
    if(newa<d){newa = d};
    if(newa%1 !=0){newa = newa.toFixed(2)}
    return newa;
}
```

```jsx
function clamp(a,b,c){
    if(a>c){a = c};
    if(a<b){a = b};
    return a;
}
```

检测数组

`arr instanceof Array`

字符串方法：[https://www.w3school.com.cn/js/js_string_methods.asp](https://www.w3school.com.cn/js/js_string_methods.asp)

`effect\(\"(.+``\d)\"`

`layer\(\"(.+)\"\)\.effect\(\"(.+``\d)\"`

**`exec()`**

[https://www.cnblogs.com/ybixian/p/12370788.html](https://www.cnblogs.com/ybixian/p/12370788.html)

需求：从124fddr323532${xxxasdsafxx}253${bnm}23354${abcd}233545xx54${666}233545xxxxx这类字符串中获取${}中的内容。注意${xxx}的个数是不确定的。

```jsx
function getExecStrs (str) {
        var reg = /\$\{(.+?)\}/g
        var list = []
        var result = null
        do {
            result = reg.exec(str)
            result && list.push(result[1])
        } while (result)
        return list
    }
```

正则测试：

[https://regexr-cn.com/](https://regexr-cn.com/)

[https://regex101.com/](https://regex101.com/)

数组深拷贝（一层）

`arrc = [...arr]`

```jsx
let arr = [1,5,6,8,9]
let arrc = []
arrc.push.apply(arrc,arr)
```
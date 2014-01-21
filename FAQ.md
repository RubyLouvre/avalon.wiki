经验教训心得体会汇总


***

自0.981版，不再支持```ms-each-el-index="xxx"```的写法了，想取index要用$outer，即`el.$outer.$index`，就是外面的$index了。

***

日期选择插件使用注意点：
在input 上写 ```ms-widget="datepicker" style="position: relative;"```
注意要在页面之初引用
`<script src="~/Scripts/avalon.require.text.js"></script>`

***

select的事件如果用`ms-change="xxx"`，它要失去焦点才会触发。可改为`ms-mouseleave="xxx"`，不过，总觉得这个`mouseleave`有些违合感。具体例子请见：[使用avalon 实现一个订座系统](http://www.cnblogs.com/rubylouvre/p/3329633.html)(注，这个例子里用的是ms-change，是不能良好工作的。)

***

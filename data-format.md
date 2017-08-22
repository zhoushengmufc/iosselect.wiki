Q:data参数的键名必须是id、value、parentId？

A:是的。

Q:如果不是怎么办呢？

A:那就遍历下，更改键名，赋值给新数组，然后再实例化。如：
``` javascript
data=[
  {aid:1,title:'北京',pid:'0'},
  {aid:2,title:'天津',pid:'0'},
  {aid:3,title:'上海',pid:'0'}
];
arr=data.map(function(col){
  return {id:col.aid,value:col.title,parentId:col.pid};
});
var iosselect=new IosSelect(1,[arr],{callback(selectOneObj){}});
```
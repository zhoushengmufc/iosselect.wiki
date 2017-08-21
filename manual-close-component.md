Q：当我的弹出框还没有关闭的时候，如果别人点了返回按钮，回到上一个页面，弹出框还在那里，应该怎么在点击返回按钮的时候，关闭弹框啊？

A：假如`var obj = new IosSelect(); `关闭的话，应该就是`obj.iosSelectLayer.close();`

Q：`var iosSelect = new IosSelect()` 那这个要写成全局变量了?

A: 是的。
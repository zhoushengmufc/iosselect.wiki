Q：**实例化日期选择器的时候，如何限制可选日期呢？**

A：此时data参数传入数组明显太过繁琐，应该传入方法来生成可选的日期。相关代码说明如下：
``` javascript
/**
 * 实例化时将用到的年份方法
 * @param  {Function} callback 回调函数，已经在组件中实现相关功能，只要把可用数据传入即可
 * @return
 */
var yearData = function(callback) {
    callback(formatYear()) //formatYear为获取可选年份的方法，参见后面代码
}

/**
 * 实例化时将用到的月份方法(用户滑动选择年份后，同样也将调用该方法)
 * @param  {integer}   year     用户选择的年份
 * @param  {Function} callback 回调函数，已经在组件中实现相关功能，只要把可用数据传入即可
 * @return
 */
var monthData = function (year, callback) {
    callback(formatMonth(year)); //formatMonth为获取可选月份的方法，参见后面代码
};

/**
 * 实例化时将用到的日子方法(用户滑动选择月份后，同样也将调用该方法)
 * @param  {integer}   year     用户选择的年份
 * @param  {integer}   month    用户选择的月份
 * @param  {Function} callback 回调函数，已经在组件中实现相关功能，只要把可用数据传入即可
 * @return
 */
var dateData = function (year, month, callback) {
    callback(formatDate(year, month)); //formatDate为获取可选日子的方法，参见后面代码
};

/**
 * 获取可选年份
 * @return {array} 可用年份数组，如只允许选择2017-01-01～2020-01-31，返回如下数组
 * [
 *     {id:2017,value:'2017年'},
 *     {id:2018,value:'2018年'},
 *     {id:2019,value:'2019年'},
 *     {id:2020,value:'2020年'}
 * ]
 */
function formatYear () {
    var arr = [];
    var now = new Date(); // 取得当前时间
    var nowYear = now.getFullYear(); // 获取当前年份，如2017年
    for (var i = nowYear; i <= nowYear + 3; i++) {
        arr.push({
            id: i + '',
            value: i + '年'
        });
    }
    return arr;
}

/**
 * 获取可选月份
 * @param  {integer} year [description]
 * @return {array} 可用月份数组，如只允许选择2017-01-01～2020-01-31，返回如下数组
 * 如果是2017-2019年：
 * [
 *     {id:1,value:'1月'},
 *     {id:2,value:'2月'},
 *     ...
 *     {id:12,value:'12月'}
 * ]
 * 如果是2020年：
 * [
 *     {id:1,value:'1月'}
 * ]
 */
function formatMonth (year) {
    var arr = [];
    if (year==2020) {
        for (var i = 1; i <= 1; i++) {
            arr.push({
                id: i + '',
                value: i + '月'
            });
        }
    }else{
        for (var i = 1; i <= 12; i++) {
            arr.push({
                id: i + '',
                value: i + '月'
            });
        }
    }
    return arr;
}
function formatDate (year, month) {
    var count;
    if (/^1|3|5|7|8|10|12$/.test(month)) {
        count=31;
    }
    else if (/^4|6|9|11$/.test(month)) {
        count=30;
    }
    else if (/^2$/.test(month)) {
        if (year % 4 === 0 && year % 100 !==0 || year % 400 === 0) {
            count=29;
        }
        else {
            count=28;
        }
    }
    else {
        throw new Error('month is illegal');
    }
    var arr = [];
    for (var i = 1; i <= count; i++) {
        arr.push({
            id: i + '',
            value: i + '日'
        });
    }
    return arr;
}

// 实例化
var iosSelect = new IosSelect(3, 
    [yearData, monthData, dateData],
    {
        title: '日期选择',
        relation: [1, 1],
        callback: function (selectOneObj, selectTwoObj, selectThreeObj) {
            //回调代码
        }
    });
});
```
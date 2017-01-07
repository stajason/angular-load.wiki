```js
// 单纯加载文件，不存在异步执行写法
$angularLoad.loadCSS('test.css').then(function() {
    resolved = true;
});
```
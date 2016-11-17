## RAL

引用RAL库

```javascript
var ral = require('node-ral').RAL
```

### ral

调用RAL访问服务

```javascript
var options = {
	data: {},         // 请求数据
	pack: 'form',     // 覆盖模板配置
	method: 'POST',
	unpack: 'json',
	path: '/'
};

ral('SERVICE_NAME', options).on('data', function (data, extras) {

}).on('error', function(error) {

});
```

ral接口中的 `options`  参数是一个对象，其中 `data` 属性为请求的数据，其余属性均为默认配置的覆盖。

举例来说如果服务默认配置的是 `GET` 请求，但是使用服务的某个特定接口时希望使用 `POST` 请求，并且不希望为这个接口单独创建一个服务配置时，可以直接通过 `options` 覆盖原有配置。

extras 中会保存一些与响应数据无关的额外数据，例如 HTTP 协议下，会返回 headers 与 statusCode。

配置:

```javascript
module.exports.DEMO = {
	 pack: 'querystring',
	 unpack: 'json',
	 protocol: 'http',
	 balance: 'roundrobin',
	 method: 'GET',
	 path: '/',
	 server: [
		 { host: 'api.example.com', port: 80}
	 ]
 }
```

请求服务

```javascript
var ral = require('node-ral').RAL;

// GET http://api.example.com/demo
ral('DEMO', {
	data: {},
	path: '/demo'
});

// POST http://api.example.com/register
ral('DEMO', {
	data: {
		username: 'foo',
		password: 'bar'
	},
	path: '/register',
	pack: 'form',
	method: 'POST'
});
```

### ral.init

ral的初始化操作，用于加载服务配置以及用户扩展的 `node-ral` 插件。每个 `node` 进程仅需要执行一次。

```javascript 
var ral = require('node-ral').RAL;
var path = require('path');

// 初始化RAL，只需在程序入口运行一次
ral.init({
    // 指定RAL配置目录
    confDir: path.join(__dirname, 'config/ral')
});
```
#### 参数说明

- `confDir` 

	格式：`String`
	用途：设置RAL的服务配置目录

- `logger` 

	格式：`Object`
	用途：设置日志配置，详细配置可以参考[yog-log](https://github.com/fex-team/yog-log)
	
- `currentIDC`

	格式：`String`
	默认值：`all`
	用途：设置当前IDC，负载均衡策略会仅使用IDC匹配的后端服务器，此配置会被配置目录中的 `idc.conf` 配置覆盖。

- `logInstance`

	格式：`Function`
	默认值：`undefined`
	用途：自定义日志库，只需要按照 RAL 指定的接口模式，就可以实现自定义日志组件的接入，替换 RAL 原始的日志框架

        ```javascript
        ral.init({
            confDir: path.join(__dirname, './config/customLogConfig'),
            logger: {
                log_path: path.join(__dirname, '../logs'),
                app: 'yog-ral',
                logInstance: function () {
                    return {
                        notice: function (msg) {
                        },
                        warning: function (msg) {
                            
                        },
                        trace: function (msg) {
                            
                        },
                        fatal: function (msg) {
                            
                        },
                        debug: function (msg) {
                            
                        }
                    }
                }
            },
            currentIDC: 'tc'
        });
        ```

### ral.getRawConf

获取服务的原始配置

```javascript
var ral = require('node-ral').RAL;
var conf = ral.getRawConf('DEMO');
```

### ral.getConf

获取服务经过标准化后的配置

```javascript
var ral = require('node-ral').RAL;
var conf = ral.getConf('DEMO');
```

标准化后的配置会在原始配置的基础上，为一些没有指定的配置添加一些系统内置的默认值，默认配置可以参考 https://github.com/fex-team/node-ral/blob/master/lib/ext/normalizer/default.js#L13-L21

### ral.setConfigNormalizer

设置自定义的配置标准化库，自定义的配置标准化库需要继承自 https://github.com/fex-team/node-ral/blob/master/lib/config/configNormalizer.js

### ral.appendExtPath

追加用户扩展的请求协议、数据格式、配置标准化功能加载路径，详见 [RAL扩展](RAL扩展)

## Middleware

通过 `Express` 中间件初始化并传递 `ral` 实例

```javascript
var ralMiddleware = require('node-ral').Middleware;

var ralOptions = {
    confDir: path.join(__dirname, 'config/ral')
}

app.use(ralMiddleware(ralOptions));

app.get('/', function (req, req, next) {
	var ral = req.RAL;
	ral('DEMO', {
	}).on('data', res.json).on('error', next);
});
```

## Config

引用Config

```javascript
var config = require('node-ral').Config;
```

### Config.enableUpdate

开启 `config` 自动更新

> 自动更新并非指 `RAL` 配置文件的热加载，而是用于通过 `ConfigNormalizer` 实时更新配置信息，`node-ral` 并没有内置引用提供这样的功能，这个功能多用于服务发现服务

```javascript
config.enableUpdate()
```

### Config.disableUpdate

关闭 `config` 自动更新

### Config.isAutoUpdateEnabled

检查 `config` 自动更新是否被激活

## Promise

node-ral 默认提供了 Promise 风格的请求接口

引用RAL Promise库

```javascript
var ralP = require('node-ral').RALPromise
```

### ral

调用RAL访问服务

```javascript
var options = {
	data: {},         // 请求数据
	pack: 'form',     // 覆盖模板配置
	method: 'POST',
	unpack: 'json',
	path: '/'
};

ralP('SERVICE_NAME', options).then(function (data) {

}).catch(function(error) {

});
```

# Node.js 入门

> 原文：<https://pub.towardsai.net/a-primer-on-node-js-ff518b78d330?source=collection_archive---------0----------------------->

## [编程](https://towardsai.net/p/category/programming)

## 这篇文章足以让您创建和使用基于节点的 web 服务器，进行 CRUD 操作，等等。

![](img/45373375af38e940921fe9b9b095b323.png)

来源——[https://en.wikipedia.org/wiki/Node.js](https://en.wikipedia.org/wiki/Node.js)

# 目录

## 1.[入门](#ff8a)

* [什么是节点](#a1fa)
* [节点架构](#0969)
* [节点如何工作](#3cf5)
* [安装节点](#d092)
* [第一个节点程序](#114d)

## 2.[节点模块系统](#576e)

* [全局对象](#cd43)
* [模块](#c412)
* [创建模块](#a80a)
* [装载一个模块](#35af)
* [模块包装函数](#05bc)
* [路径模块](#e22c)
* [操作系统模块](#2320)
* [事件模块](#dfb8)
* [事件论据](#ff17)
* [文件系统模块](#bd04)
* [HTTP 模块](#5d20)

## 3.[节点包管理器](#9b4f)

* [package.json](#c0b2)
* [安装一个节点包](#bd96)
* [使用一个包](#c901)
* [包依赖关系](#fd8a)
* [NPM 软件包和源代码管理](#d2c2)
* [语义版本](#21ac)
* [列出所有已安装的软件包](#14d0)
* [查看软件包的注册表信息](#adee)
* [安装特定版本的软件包](#886a)
* [更新本地包](#e406)
* [DevDependencies](#5d24)
* [卸载软件包](#56df)
* [使用全局包](#fb24)
* [发布一个包](#2ece)
* [更新已发布的包](#ef69)

## 4.[使用 Express 构建 RESTful APIs](#8810)

* [RESTful 服务](#e717)
* [介绍快递](#1d00)
* [构建您的第一个 Web 服务器](#d810)
* [节点门](#6aef)
* [环境变量](#ab3d)
* [路线参数](#854f)
* [处理 HTTP GET 请求](#c6b5)
* [处理 HTTP POST 请求](#d6c5)
* [使用 Postman 或 Thunder 客户端调用端点](#f37a)
* [输入验证](#2ee0)
* [处理 HTTP 上传请求](#48e2)
* [处理 HTTP 删除请求](#e98b)

## 5.[表达高级话题](#d465)

* [中间件](#cc8d)
* [创建定制中间件](#ffdf)
* [内置中间件](#835e)
* [第三方中间件](#7841)
* [环境变量](#0f52)
* [配置](#3aad)
* [调试](#2cb1)
* [模板引擎](#70a5)
* [构建代码](#cb39)

## 6.[异步 JavaScript](#f86b)

* [异步与同步代码](#f8dd)
* [处理异步代码的模式](#6bee)
* [回调](#3819)
* [承诺](#3150)
* [用承诺代替回调](#da60)
* [办理并联承诺](#1d39)
* [异步&等待](#9f51)

## 7.用猫鼬进行 CRUD 操作

* [简介](https://towardsdatascience.com/crud-create-read-update-delete-operations-on-nosql-database-mongodb-using-node-js-3979573b9b24#94cb)
* [设置 MongoDB (NoSQL)](https://towardsdatascience.com/crud-create-read-update-delete-operations-on-nosql-database-mongodb-using-node-js-3979573b9b24#0e3d)
* [同步与异步执行](https://towardsdatascience.com/crud-create-read-update-delete-operations-on-nosql-database-mongodb-using-node-js-3979573b9b24#bf3b)
* [创建模式、模型、对象](https://towardsdatascience.com/crud-create-read-update-delete-operations-on-nosql-database-mongodb-using-node-js-3979573b9b24#1141)
* [创建(同步)](https://towardsdatascience.com/crud-create-read-update-delete-operations-on-nosql-database-mongodb-using-node-js-3979573b9b24#dc7d)
* [创建(异步)](https://towardsdatascience.com/crud-create-read-update-delete-operations-on-nosql-database-mongodb-using-node-js-3979573b9b24#1018)
* [改为(同步)](https://towardsdatascience.com/crud-create-read-update-delete-operations-on-nosql-database-mongodb-using-node-js-3979573b9b24#fae5)
* [读取(异步)](https://towardsdatascience.com/crud-create-read-update-delete-operations-on-nosql-database-mongodb-using-node-js-3979573b9b24#8677)
* [更新(同步)](https://towardsdatascience.com/crud-create-read-update-delete-operations-on-nosql-database-mongodb-using-node-js-3979573b9b24#fbf2)
* [更新(异步)](https://towardsdatascience.com/crud-create-read-update-delete-operations-on-nosql-database-mongodb-using-node-js-3979573b9b24#42ca)
* [删除(同步)](https://towardsdatascience.com/crud-create-read-update-delete-operations-on-nosql-database-mongodb-using-node-js-3979573b9b24#d25a)
* [更新(异步)](https://towardsdatascience.com/crud-create-read-update-delete-operations-on-nosql-database-mongodb-using-node-js-3979573b9b24#d4a6)
* [资源&引用](https://towardsdatascience.com/crud-create-read-update-delete-operations-on-nosql-database-mongodb-using-node-js-3979573b9b24#fb6b)

## 8.[Mongo 数据验证](#7e55)

* [验证](#9a52)
* [内置验证器](#832b)
* [自定义验证器](#e933)
* [异步验证器](#4a91)
* [验证错误](#3c0b)
* [模式类型选项](#94bb)

## 9.[认证&授权](#a699)

* [简介](#be5f)
* [创建用户模型模式](#f42c)
* [注册用户](#1b10)
* [使用 Lodash](#1867)
* [哈希密码](#97ed)
* [认证用户](#af03)
* [JSON Web 令牌(JWT)](#8539)
* [生成认证令牌](#275e)
* [设置响应头](#5d2d)
* [授权中间件](#ecb4)
* [获取当前用户](#60a8)

## 10.[处理和记录错误](#9abd)

* [拒绝承诺的处理](#4064)
* [快递错误中间件](#411c)
* [使用快速异步错误](#23a6)
* [记录错误](#d412)
* [记录到 MongoDB](#0932)
* [处理未捕获的异常](#6274)
* [未处理的承诺拒绝](#d03a)
* [代码重构](#539c)

## [参考文献&资源](#fc01)

包含所有与本文相关的代码和依赖项，可以在这里找到：[https://github.com/bala-codes/A-Primer-on-Node.js](https://github.com/bala-codes/A-Primer-on-Node.js)

大多数部分都包含后续工作所需的代码块，如果您想在执行过程中也执行这些代码，可以克隆 repo。

软件包列表存在于相应目录下的 `package.json` 文件中，并使用 `npm install` 进行安装

# 一、开始

## 1.什么是节点

节点是一个在浏览器外执行 JavaScript 代码的运行时环境。它通常用于构建后端服务，如支持 Web 应用程序、移动应用程序等的 API。在生产环境中，它也是超快的和高度可伸缩的。除此之外，它还可以快速构建，与其他后端服务相比需要更少的代码行，更少的文件，可以处理更多的请求，并提供更快的响应时间。

## 2.节点架构

每一个 javascript 代码都需要一个 javascript 引擎将其转换成机器代码，以供机器理解和代码执行。浏览器提供了运行时环境。

Node 使用 Google 构建的一个名为 V8 engine +其他模块的 javascript 引擎来处理 node.js 程序。

同样，node 不是一个框架，它只是一个用于执行 javascript 代码的运行时环境。

## 3.节点如何工作

Node 是高度可扩展的、数据密集型的，并且可以创建实时应用。这是因为非阻塞(异步)的操作形式。

这意味着单个线程异步地服务/处理多个请求。请求可以是从数据库获取一段数据或执行任何 HTTP 动词，因为它们不等待任何请求完成，所以是高效的。

你可能会问，线程先前发起的请求的响应发生了什么，这些响应被送入一个叫做事件队列的东西，节点不断地监视事件队列，当它在事件队列中发现任何消息时，它就处理它。

Node 是 I/O 密集型应用的理想选择，而不是需要更多时间来执行计算的 CPU 密集型操作。

## 4.安装节点

从[这里](https://nodejs.org/en/)下载最新的节点版本。

现在运行安装程序，通过运行 `node --version` 打开 CMD 来检查版本。

## 5.第一节点程序

创建一个新文件 `app.js`。显然是一个 Hello World

```javascript
function greet(){
     console.log('Hello World');
}
greet()
```

在 CMD 中运行程序，`node app.js`

# 二、节点模块系统

## 1.全局对象

在 node anywhere 中可以访问一些对象和函数。其中一些是

```javascript
console.log() (or) global.console.log()
setTimeout()
clearTimeout()
setInterval()
clearInterval()
```

它们被称为全局对象。

## 2.模块

有一个冲突，在不同的 node.js 程序中声明了两个具有相同函数名的函数，它们会产生全局冲突。

因此，为了解决这个问题并使代码更简洁，我们使用了模块，我们可以在这些模块中定义相同的变量或函数，并相应地调用它们。

节点应用程序中的每个文件都被视为一个模块。文件中定义的变量或函数是作用域。默认情况下，它们在文件之外是不可见的，我们需要显式导出它们。

## 3.创建模块

让我们创建一个简单的模块来发送 HTTP 请求。

`first_module.js`

```javascript
var url = 'https://google.com'
function get(message){
     // Send a HTTP request
     { ... }
     console.log(message)
}
// Make get function available outside the program
module.exports = get;
```

## 4.加载模块

现在，让我们加载上一步中导出的模块。确保上述文件和当前文件在同一个文件夹中。

`app.js`

```javascript
const get_method = require('./first_module')
console.log(get_method('Some message'))
```

## 5.模块包装函数

一般来说，节点不直接执行我们的代码，而是将代码封装在一个函数中，如下所示，然后再导出。

```javascript
(function (exports, require, module, __filename, __dirname){
   '''
      your codes goes here
   '''
})
```

这就是 node 如何包装我们在任何 node js 程序中编写的函数，并使其在其他地方可用。

## 6.路径模块

有一些非常简单的模块已经内置到节点中，我们可以直接使用它们。所以让我们看看其中的一些。

你可以在这里找到所有内置模块[。](https://nodejs.org/dist/latest-v16.x/docs/api/)

现在让我们来解决路径模块的一些功能。你可以找到所有包含在路径模块中的功能，在这里可以找到[。](https://nodejs.org/dist/latest-v16.x/docs/api/path.html)

`app.js`

```javascript
// Look modules inside core of Node
const path = require('path')
var pathObj = path.parse(__filename);
console.log('pathObj',pathObj)
// The output will be the properties of the current js file.
```

此外，我们还会看到节点中的其他一些模块。

## 7.操作系统模块

操作系统模块揭示了一些与我们正在运行的这个节点应用程序的操作系统相关的属性。

`app.js`

```javascript
// Look modules inside core of Node
const os = require('os')
var totalMemory = os.totalmem();
var freeMemory = os.freemem();
console.log('Total Memory', totalMemory);
console.log(`Free Memory: ${freeMemory}`); // ECMAScript 6
```

更多操作系统内部可用的功能可以在[这里](https://nodejs.org/dist/latest-v16.x/docs/api/os.html)找到。

## 8.事件模块

事件是表明某事已经发生的信号。

有很多可用的函数，所以我们研究其中的一些。这里我们简单地创建/注册一个监听器，一旦它被调用，我们就发出消息。

`app.js`

```javascript
// Look modules inside core of Node
const EventEmitter = require('events'); // CLASS --> EventEmitter
// Since EventEmitter is a Class, let's create a instance of the class to access the methods inside it.
const emitter = new EventEmitter(); // OBJECT --> emitter
// Register a listener
emitter.on('messageReceived', function() {
   console.log('Received');
});
// Raise an event
emitter.emit('messageReceived');
```

事件中可用的更多功能可以在[这里](https://nodejs.org/dist/latest-v16.x/docs/api/events.html)找到。

## 9.事件参数

事件是表明某事已经发生的信号。现在将一些事件参数与箭头函数结合起来

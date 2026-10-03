
此外，我们在几乎每个路由中都使用了大量的 `try-catch` 块，因此我们定义了一个通用函数来处理它，并将参数传递给我们的路由。

```
function asyncMiddleware(handler){
  return async (req, res, next) => { 
    // Standard express route handler
    try{
      await handler(req, res);
    }catch(ex){
      next(ex)
    }
  }
}
module.exports = asyncMiddleware
```

然后包装我们的路由，并将处理程序传递给函数。

```
router.get('/', auth, asyncMiddleware(async (req, res) => {
  const allMovies = await movieClass.find().sort('movieName')
  res.send(allMovies)
}));
```

## 3. 使用快速异步错误

当我们在 `asyncMiddleware` 函数中包装我们所有的路由时，这又是一件麻烦的事情，幸运的是，在为我们做这项工作时有一个 package `express-async-errors`。

安装它并像`require('express-asunc-errors')`一样在 `index.js` 中调用它，它会处理所有的路由，所以您可以从路由中删除 `asyncMiddleware` 包装。

## 4. 记录错误

为了记录错误，我们可以使用一个名为 `Winston` 的包。

它有像 `console`、`HTTP`、`file` 这样的传输方法，或者只显示错误，或者将错误发送到 `HTTP` 地址，或者保存到文件中。

```
winston.add(new winston.transports.File({ filename: 'combined.log' }))
```

此外，它有扩展插件存储在 `MongoDB`，`Redis` 等。

因此，我们修改错误处理程序，将消息记录在一个文件中。

```
function errorHandling(err, req, res, next){ 
  // Log the Exception
  winston.log('error', err.message, err) 
  // Logging level - error, warning, info, verbose, debug, silly
  res.status(500).send('Something failed. Please try again')
}
module.exports = errorHandling
```

`combined.log`

更多关于那个[这里](https://www.npmjs.com/package/winston)。

## 5. 记录到 MongoDB

要将日志直接存储在 `MongoDB` 中，而不需要手动创建 `CRUD` 操作，我们可以使用 `Winston` 的另一个库。

```
// npm install winston-mongodb@3.0.0
winston.add(new winston.transports.MongoDB({
  db: 'mongodb://localhost/movies',
  level: 'error' 
}))
```

就是这样，如果我们遇到任何错误，它会将错误直接记录到 `MongoDB` 中。

`MongoDB` 中的错误

## 6. 处理未捕获的异常

并非所有的错误都发生在路由内部。有时我们可能会在外部得到错误，而当前的实现无法找到它们，所以我们需要给 `Winston` 添加一个新方法来记录这些错误。

```
process.on('uncaughtException', (ex) => {
  console.log('Some uncaught Excpetion')
  winston.error(ex.message, ex)
})
// throw new Error('Something went down')
```

## 7. 未处理的承诺拒绝

这里我们处理未处理的异常和未处理的承诺拒绝。注意：它将停止节点服务器。

```
winston.handleExceptions(
  new winston.transports.File({filename: 'uncaughtExceptions.log'})
)
process.on('unhandledRejection', (ex) => {
  throw ex;
})
// Error simulation
const p = Promise.reject(new Error('Promise failure'))
p.then( () => console.log('Done'))
```

## 8. 代码重构

启动文件 `index.js` 不应该包含我们在项目中使用的所有参数，所以我们必须将路由、日志、数据库等分开，放在不同的文件中以便于调试。

所以我已经这样做了，并把新代码放到了 `Github` 的仓库里，你可以在那里下载并播放。

祝贺你到达终点。

## 参考和存储库

包含所有与本文相关的代码和依赖项，可以在这里找到：[https://github.com/bala-codes/A-Primer-on-Node.js](https://github.com/bala-codes/A-Primer-on-Node.js)

在那之前，下次见。

**文章作者：**

**BALAKRISHNAKUMAR V**

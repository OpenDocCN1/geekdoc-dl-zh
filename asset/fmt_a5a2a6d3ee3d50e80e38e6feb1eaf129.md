
由于采用了**多级构建**，我们将尺寸缩小了>5倍。在最后加上这个简单的加法，图像**现在只有大约100mb**（仍然很大，但是好得多）。

```
FROM node:14.15.1-alpine AS base
ENV NODE_ENV production

# Install dependencies
# python make and g++ are needed for native deps
RUN apk add --no-cache bash python make g++

# Setup the app WORKDIR
WORKDIR /app/crawler

# Copy and install dependencies separately from the app's code
# To leverage Docker's cache when no dependency has change
COPY package.json yarn.lock ./

# Install dev dependencies
RUN yarn install --production=false --frozen-lockfile --ignore-optional

# This the rest of the code, no cache at this point
COPY . /app/crawler

# Build and keep only prod dependencies
RUN true \
  && yarn build \
  && yarn install --production=true --frozen-lockfile --ignore-optional

# Final Image
FROM node:14.15.1-alpine as web
USER node
WORKDIR /app/crawler
COPY --from=base --chown=node:node /app/crawler /app/crawler
EXPOSE 8000
```

### 前端捆绑尺寸

你可能认为大规模的性能只涉及到改进后端代码，但是一个缓慢的用户界面在用户心目中意味着一个缓慢的产品。对我们来说，更多的客户预期意味着为更多的人提供静态文件，这意味着大量的捆绑包，这意味着大量的加载时间、糟糕的UX和大量的带宽成本。因此，虽然后端性能是我们的主要关注点，但我们也借此机会开发了前端产品包。关于如何启用树抖动和优化`webpack`捆绑包有很多细节，所以我将简单总结一下我们所做的工作。

多亏了`webpack-bundle-analyzer`，你可以很快拥有你的`Javascript`代码的地图，并找到应该在那里或不在那里的东西。我们发现我们的代码是包大小的10%，有十几个页面和数百个组件。然而，我们的主要依赖项：`React.js`、`Monaco Editor`（也就是`vscode editor`）、`React Feather`、`Prettier`（与`Monaco`结合使用）等构成了有效负载的主要部分，并不是所有的东西都经过了正确的树抖动和优化。

![](img/08352e0f8b6446813f47c37a07c0ca5a.png)

以下是我们的建议：

*   `SVG`会占据相当大的空间；仅仅通过正确压缩它们，我们就节省了将近`500kb`
*   `tsconfig.json`中的`"module": "esnext"`需要启用树抖动
*   有些封装不是树摇动的，但是您可以使用`NormalModuleReplacementPlugin`或`null-loader`轻松丢弃该部分
*   当你不能减少你的包的大小时，`Webpack`块肯定会有所帮助
*   如果使用`nginx`，`gzip:on`不足以启用`gzip`压缩，还需要指定`gzip_types`

经过几次调整，我们从`7.6MB`（`1.8MB gzipped`）压缩到`5.9MB`（`1.2MB gzipped`），因此大小减少了33%。

![Bandwidth cost, with sharp drop at the end of September ](img/06068c55168606671f1beea620dabf00.png)

Bandwidth cost, with sharp drop at the end of September

## 结论

我们的爬虫一直以稳定性第一、性能第二为宗旨，因为**我们相信人们更需要一个可靠的工具**而不是一个快速失效的工具。然而，我们错过了许多轻松的性能胜利，这些胜利从来没有成为我们的首要任务，因为事情只是在工作。

拥有一个新项目和新方向有助于将这些主题放回路线图中，也有助于我们为我们的产品构建更美好的未来。

![Number of running crawlers with Netlify spike at the start of october](img/037a0a16e32a15db85bd55d1393fc0f7.png)

Number of running crawlers with Netlify spike at the start of October

我们现在不仅更有信心，而且自修复以来，我们已经增加了我们的负载，我们有信心在未来一年内实现10倍的增长——这是由我们增强的技能和对任何并行和分布式系统的特定需求的理解以及实现50%性能提升的成功推动的。

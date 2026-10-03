
好消息——现在，用户可以在您的应用中访问单个产品的详细信息页面！🎉添加了这个功能后，我们可以开始跟踪用户交互，看看有什么趋势。对于我们的应用程序，我们将考虑一个“趋势项”，即用户持续交互的项。

由于我们的应用程序除了点击产品之外不包含任何交互，所以每当有人点击商品并导航到商品的详细页面时，我们都会记录一个到 Algolia 的转换事件。通常，如果我们的应用程序有更多的特性，我们可能会使用“添加到购物车”按钮交互作为转换事件。你可以在这里了解更多关于事件和向 Algolia [发送事件的信息](https://www.algolia.com/doc/guides/sending-events/getting-started/)。

## 设置即时搜索

我们需要安装来自 Algolia 的三个包，以帮助我们实现基于用户点击记录转换事件的预期目标。这些包是`algoliasearch`、`react-instantsearch-dom`和`search-insights`。

您可以使用以下命令将它们一次性安装到项目的`client`目录中：

```
npm i algoliasearch react-instantsearch-dom search-insights
```

为了跟踪用户交互，我们需要设置 [InstantSearch](https://www.algolia.com/doc/guides/building-search-ui/what-is-instantsearch/js/)，这是一个开源 UI 库，支持各种搜索功能，包括将 Algolia 跟踪组件嵌入其实现中的能力。

首先将以下导入语句添加到`client/src/App.js`：

```
import aa from 'search-insights';
import algoliasearch from 'algoliasearch';
import { InstantSearch, Configure } from 'react-instantsearch-dom';
```

接下来，在`App()`函数声明的顶部添加以下内容：

```
const searchClient = algoliasearch(
  process.env.REACT_APP_ALGOLIA_APP_ID,
  process.env.REACT_APP_ALGOLIA_API_KEY
);

aa('init', {
  appId: process.env.REACT_APP_ALGOLIA_APP_ID,
  apiKey: process.env.REACT_APP_ALGOLIA_API_KEY
});
```

上面通过 Algolia Search 初始化了一个搜索客户端，我们可以将它传递给 Algolia 的`InstantSearch`组件以及一个 search insights 实例，帮助记录用户交互。

接下来，我们将把每条路线的组件包装在一个`InstantSearch`组件中，并添加一个`Configure`组件，该组件专门支持在`InstantSearch`实例中跟踪点击。在您的`App.js`的`return()`语句中，用以下代码替换`<Routes>`标记中的代码：

```
<Route
  exact
  path="/"
  element={
    <InstantSearch searchClient={searchClient} indexName="products">
      <Configure clickAnalytics />
      <ProductsList products={products} />
      <Bot />
    </InstantSearch>
  }
/>
<Route
  exact
  path="/products/:id"
  element={
    <InstantSearch searchClient={searchClient} indexName="products">
      <Configure clickAnalytics />
      <ProductIndividual />
      <Bot />
    </InstantSearch>
  }
/>
```

每条路线的组件都用一个`InstantSearch`包装器包装，该包装器接收从`algoliasearch`初始化的`searchClient`。此外，它接受一个与您的产品同步到的 Algolia 索引相对应的`indexName`——在本例中，它是`products`。

## 添加事件到日志洞察

现在一切都已配置完毕，我们可以开始在主页上跟踪产品的转换事件了。更新`client/src/components/ProductsList.js`文件中的代码，如下所示：

```
import React from "react";
import { Link } from "react-router-dom";
import PropTypes from "prop-types";
import ProductItem from "./ProductItem";
import "./ProductsList.css";
import aa from "search-insights";
import { connectHitInsights } from "react-instantsearch-dom";

function Product({ products }) {
  return (
    <div className="products" id="products">
      {products.map((product) => (
        <Link
          to={`/products/${product.id}`}
          state={{ selectedProduct: product }}
          key={product.id}
          onClick={() => {
            aa("convertedObjectIDs", {
              userToken: "user-1",
              index: "products",
              eventName: "Product conversion",
              objectIDs: [product.id],
            });
          }}
        >
          <ProductItem product={product} />
        </Link>
      ))}
    </div>
  );
}

Product.propTypes = {
  products: PropTypes.array,
};

const ProductsList = connectHitInsights(aa)(Product);
export default ProductsList;
```

我们在这里做了一些更新：

- `aa`和`connectHitInsights`作为进口增加。
- 组件的函数声明`ProductsList()`已重命名为`Product()`——这是为了我们可以在文件末尾使用`connectHitInsights()`函数将组件的声明连接到 Algolia 的 Insights API，然后将其存储并导出为`ProductsList`组件。这是在文件末尾的以下代码行中完成的：
  ```
  const ProductsList = connectHitInsights(aa)(Product);
  ```
  由于这一变化，当拉动`Product()`组件初始化下面的`propTypes`时，`ProductsList`也被换成了`Product`。
- `Link`组件添加了一个`onClick()`监听器。因为我们将用户点击产品视为转换，所以每当用户点击产品时，`onClick()`监听器将使用`search-insights`库中的`aa`来记录一个[`convertedObjectIDs`事件](https://www.algolia.com/doc/api-reference/api-methods/converted-object-ids/)。`aa`事件记录还需要一些其他参数：
  - 一个`userToken`，我们硬编码为`user-1`。这是一个唯一的用户 ID——如果您为您的应用程序使用单独的用户帐户，您将检索当前用户的 ID 并在此处填充它。
  - 一个`index`，这是我们的产品所对应的 Algolia 指数，在这种情况下，它是`products`。
  - 这可以是你想要的任何东西。
  - `objectIDs`——这是一系列与此事件相关的产品。因为我们的应用程序为每一次产品点击记录一个事件，所以我们总是只传入一个产品 ID。

## 确认事件正在被发送到 Algolia

至此，向 Algolia 发送转换事件的所有设置都已添加完毕。但是……这些事件在哪里结束？我们怎么知道所有的重担是否值得？

答案很简单——你可以进入 Algolia 仪表盘的[事件](https://www.algolia.com/events/studio)部分！本节由两部分组成：

- [事件中心](https://www.algolia.com/events/studio)，将显示过去 7 天发送到 Algolia 的所有事件的仪表板：![](img/32a120a7971999e531cdf66b0c954d05.png)
- [事件调试器](https://www.algolia.com/events/debugger)，它显示了事件进来时的详细的、逐个事件的分解：![](img/5bf29f5213962e9db0c417fdb7fd8378.png)

当您看到您的活动出现在 Algolia 界面上并带有`200`状态代码时，您就知道这些活动已成功发送。要了解更多关于调试和验证事件的信息，你可以访问[这篇文章](https://www.algolia.com/doc/guides/sending-events/validating/)。

## 最终前沿：表面趋势产品推荐

此时，您成功地将应用用户的转化事件发送到了 Algolia。现在你有了所有这些漂亮的数据，你该怎么处理呢？

介绍 [Algolia 推荐](https://www.algolia.com/doc/guides/algolia-recommend/overview/)——一个易于使用的 Algolia 功能，它获取事件数据，训练机器学习模型识别数据中的期望模式，然后将信息显示在您的网站上！

虽然这听起来可能很复杂，但 Algolia 让它变得非常简单——你需要做的只是收集事件并提交表单，然后他们会做剩下的事情。但是，要确保为您想要使用的推荐模型收集正确类型的事件。您可以在此查看各型号的[要求](https://www.algolia.com/doc/guides/algolia-recommend/overview/#events-requirements-for-the-models)。

### 生成推荐模型

对于这个特定的教程，我们将为“趋势推荐”生成一个推荐模型，这需要在 3 天的时间内对一个特定的索引进行至少 500 次转换事件。要获得您需要的数据，您可以暂时在这里暂停，让您的应用程序有机地生成这些事件，或者我们可以走捷径，生成一个事件数据的 [CSV](https://www.algolia.com/doc/guides/algolia-recommend/how-to/csv-upload/?utm_medium=page_link&utm_source=dashboard)。为了测试本教程，我们创建了一个假的 CSV，它包含名为`userToken`、`timestamp`、`objectID`、`eventType`和`eventName`的列。然后，我们为 3 个不同的日子生成 3 个不同的时间戳，用这些时间戳填充`timestamps`列，并为我们的索引中的产品随机添加`objectID`。

一旦你有了你的数据，在你的仪表板上进入[推荐模型](https://www.algolia.com/recommend/models)页面，选择“趋势推荐”选项。对于数据源，请选择您用来存储电子商务商店商品的索引。

第二步，添加您的数据。如果您在 3 天内手动生成了 500 个转换事件，则可以跳过这一步，除非除了您选择作为数据源的事件之外，还有任何事件记录到其他索引中。如果您已经创建了包含所有活动数据的 CSV，您将在此步骤中使用“上传 CSV”按钮上传它。

接下来，确保选择了“趋势项目”选项。然后，您可以单击“开始训练”按钮。您推荐的模型将开始训练，根据您拥有的数据，训练可能需要几分钟到几个小时。当您在模型页面上看到类似以下内容时，您就知道您的模型已经完成了训练：

![](img/645c4272d3b2a74d014cf22a941c77e5.png)

如果您遇到任何问题或模型失败，您可能需要检查您的数据和模型所需的数据标准，以确保一切按预期运行。一旦您做出了任何需要的更改，您总是可以提交带有新数据的模型来重新训练它。你可以点击查看完整的 Algolia 推荐设置指南[。](https://www.algolia.com/doc/guides/algolia-recommend/how-to/set-up/)

### 在 App 上表面趋势项目

一旦你的模型被训练好，你就可以把这些生成的建议放到你的应用中。Algolia 通过两个库使这个过程变得简单明了：`@algolia/recommend-react`和`@algolia/recommend`。将它们都安装到您项目的`client`目录中：

```
npm i @algolia/recommend-react @algolia/recommend
```

为了提供建议，我们将创建一个新的组件，它将从我们的趋势项目模型中提取数据，然后在 UI 中呈现出来。

在`client/src/components`中，创建一个名为`RecommendationCard.js`的文件。这将是一个`RecommendationCard`组件，一个类似于`ProductIndividual`组件的简单组件，它将把关于产品的数据作为道具，并在其上显示特定信息：

```
// client/src/component/RecommendationCard.js
import React from "react";
import PropTypes from "prop-types";

function RecommendationCard({ product }) {
  return (
    <>
      <div className="rec__card">
        <img
          className="rec__image"
          src={product.image?.url}
          alt={product.name}
        />
        <div className="rec__info">
          <h4 className="rec__name">{product.name.toUpperCase()}</h4>
        </div>
      </div>
    </>
  );
}

RecommendationCard.propTypes = {
  product: PropTypes.object,
};

export default RecommendationCard;
```

添加完`RecommendationCard`后，在`client/src/components`中创建一个`Recommendations.js`文件，这是一个通用`Recommendations`组件，包含从 Algolia 发送的每个趋势项的`RecommendationCard`：

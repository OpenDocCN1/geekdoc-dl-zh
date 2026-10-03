
搜索客户端和索引名称在方法初始化中调用，其他的在插件的`transformSource`函数中使用，该函数负责在从我们的远程源（这里是 Algolia API）检索到数据后转换数据。

现在，让我们将这个插件添加到我们的`Autocomplete`实例中，并检查一切是否如预期的那样工作。

```
// Memoize plugins to then leverage useCallback hooks
const plugins = useMemo(() => {
  const querySuggestionPlugin = createSuggestionsPlugin(
    searchClient,
    indexName as string,
    (query) => {
      setSearchState((searchState) => ({
        ...searchState,
        query: query,
      }));
    },
    (item) => console.log(item),
    SuggestionComponent
  );

  return [querySuggestionPlugin];
}, []);
```

如果我们刷新浏览器，当我们在搜索输入中键入时，我们应该会看到商店名称，这意味着我们的插件功能齐全！

## 创建我们自己的插件，用地图框添加兴趣点搜索

除了通过名称或城市名称搜索来找到特定的商店，用户还应该能够搜索给定的位置，然后找到该位置周围的所有商店。

最好的方法是地理编码服务。这里，我们将使用地图框位置 API。来自最终用户的每个新搜索都会触发对此 API 的新请求，返回位置名称及其纬度和经度信息。一旦用户选择了一个结果，我们可以使用`lat/long`属性来触发针对 Algolia API 的地理搜索，并检索该位置周围的商店。

要创建你的自定义插件，你需要[实现一个给定的接口](https://www.algolia.com/doc/ui-libraries/autocomplete/core-concepts/plugins/%23building-your-own-plugin)。

在我们的例子中，为了减少对 Mapbox API 的 API 调用次数，我们使用了一种去抖动策略：

- 避免在每次击键时都发送 API 调用，但只在经过一段时间间隔后才发送，在我们的例子中是 300 毫秒。
- 基于一个。首先，它将超时设置为作为参数传递的值。如果在超时结束前再次调用该函数，那么它将清除该函数，并以相同的持续时间再次设置它。

### 让我们构建 Mapbox API 请求

在创建插件之前，我们想创建一段负责调用 Mapbox API 的代码。

```
const mapboxURL = `https://api.mapbox.com/geocoding/v5/mapbox.places/${encodeURIComponent(
    query
  )}.json`;
  const requestParams = {
    ...options,
    types: options.types,
    country: options.country,
    access_token: process.env.REACT_APP_MAPBOX_TOKEN,
  };

  const endpoint = [
    mapboxURL,
    qs.stringify(requestParams, { arrayFormat: 'comma' }),
  ].join('?');
```

注意：您可以在 Mapbox docs 中找到请求的所有可用参数。

#### 将结果作为源插件传递给 Autocomplete

现在，我们需要将这个函数连接到我们的自动完成功能。这个想法是将结果传递给由`Autocomplete`等待的响应，并将其封装在一个函数中以便重用。

```
const createMapboxGeocodingPlugin = (
  options: IMapboxRequestParameters,
  HitComponent: React.ComponentType < { item: IMapboxFeature; onClick: (item: IMapboxFeature) => void;
  } > ,
  onClick: (result: IMapboxFeature) => void
) => {
  return {
    getSources({
      query
    }: {
      query: string
    }) {
      const mapboxURL = `https://api.mapbox.com/geocoding/v5/mapbox.places/${encodeURIComponent(
        query
      )}.json`;
      const requestParams = {
        ...options,
        types: options.types,
        country: options.country,
        access_token: process.env.REACT_APP_MAPBOX_TOKEN,
      };

      const endpoint = [
        mapboxURL,
        qs.stringify(requestParams, {
          arrayFormat: 'comma'
        }),
      ].join('?');

      return debouncedFetch(endpoint)
        .then((response: any) => response.json())
        .then((data: IMapboxGeocodingResponse) => {
          return [{
            sourceId: 'mapboxPlugin',
            getItems() {
              return data.features;
            },
            templates: {
              header() {
                return 'Mapbox Places results'
              },
              item({
                item
              }: {
                item: IMapboxFeature
              }) {
                return ( &
                  lt; HitComponent item = {
                    item
                  }
                  onClick = {
                    (item: IMapboxFeature) => onClick(item)
                  }
                  />
                );
              },
              noResults() {
                return 'No results.';
              },
            },
          }, ];
        });
    },
  };
};
```

这段代码将新插件添加到我们的`Autocomplete`实例中。

和以前一样，我们现在想将插件添加到我们的 Autocomplete 实例中。

```
const plugins = useMemo(() => {
  const mapboxGeocodingPlugin = createMapboxGeocodingPlugin({
      fuzzyMatch: true,
      autocomplete: true,
      types: ['country', 'place', 'poi'],
      country: ['FR', 'BE', 'GB', 'DE', 'CH', 'IT', 'ES'],
      access_token: process.env.REACT_APP_MAPBOX_TOKEN!,
    },
    MapboxAddressComponent,
    (item) => {
      setCurrentStoreCoordinates([item.geometry.coordinates[0], item.geometry.coordinates[1]])
    }
  );

  const querySuggestionPlugin = createSuggestionsPlugin(
    searchClient,
    indexName as string,
    (query) => {
      setSearchState((searchState) => ({
        ...searchState,
        query: query,
      }));
    },
    (item) => setCurrentStoreCoordinates([item._geoloc.lng, item._geoloc.lat]),
    SuggestionComponent
  );

  return [mapboxGeocodingPlugin, querySuggestionPlugin];
}, []);
```

注意：在我们的实现中，我们将结果限制在几个国家和几类地方，所以 MapBox API 返回最相关的结果。您可以根据需要调整这些变量。

```
types: ['country', 'place', 'poi'],
country: ['FR', 'BE', 'GB', 'DE', 'CH', 'IT', 'ES'],
```

一旦完成，我们现在可以检查我们的应用程序，看看地图框结果是否已经添加到我们的自动完成。让我们在搜索栏中键入“Marsel”，看看我们是否能找到位于马赛-普罗旺斯机场外的商店…

![Store Locator - Autocomplete preview](img/a9aed7aa000bf15f6aaecb93e03c811e.png)

而且它似乎正在工作！万岁！

### 将点击的信息传递给我们的即时搜索实例

既然用户可以在 Autocomplete 下拉列表中选择一个结果，我们希望将信息传递给 InstantSearch 实例，这样我们就可以：

- 显示所选商店位置及其详细信息
- 使用所选位置的纬度和经度运行 Algolia 地理搜索，检索并显示离该位置最近的商店

因为我们将使用地理位置坐标，这个方法对两个插件都有效。

### 创建存储当前坐标的位置

为了在自动完成中存储所选的地点/商店，让我们创建一个状态变量来存储这些数据，我们称之为`currentStoreCoordinates`

```
const [currentStoreCoordinates, setCurrentStoreCoordinates] = useState< [number, number] | null >(null);
```

#### 创建处理程序

接下来，让我们创建一个方法，它根据我们单击的元素更新这个存储。从`createSuggestionsPlugin`返回的条目将有一个带有`lat`和`lng`键的`_geoloc`对象，它们本身来自存储在 Algolia 索引中的记录。

由`createMapboxGeocodingPlugin`返回的项目将有一个几何对象，带有一个坐标数组。

首先，让我们创建一个方法来处理对建议的点击：

```
const handleClickOnSuggestion = (hit: Hit) => {
  const { lat, lng } = hit._geoloc;
  const coordinates: [number, number] = [lng, lat];
  setCurrentStoreCoordinates(coordinates);
  setCurrentStoreName(hit.name)
  setIsOpen(true)
};
```

将它作为`onClick`处理程序添加到`querySuggestionPlugin`实例中。

现在，让我们更新地图框插件的`onClick`处理程序：

```
(item) => setCurrentStoreCoordinates([item.geometry.coordinates[0], item.geometry.coordinates[1]])
```

#### 将纬度和经度传递给即时搜索和我们的组件

在第 2 部分，我们配置了我们的`<InstantSearch/>`包装器：

```
<Configure aroundLatLngViaIP={true} />
```

现在，我们将利用`aroundLatLng`属性来触发基于纬度和经度参数的地理搜索。

```
&lft;Configure
    aroundLatLngViaIP={!currentStoreCoordinates?.length}
    aroundLatLng={!!currentStoreCoordinates?.length ? '' : currentStoreCoordinates?.join(',')} />
```

这一次，我们将`aroundLatLngViaIP`设置为真或假，这取决于`currentStoreCoordinates`的状态。如果`currentStoreCoordinates`为空，我们将`aroundLatLngViaIP`设置为 true 并基于用户的 IP 地址执行地理搜索，否则我们将坐标作为字符串传递给`aroundLatLng`以使用这些坐标执行地理搜索！仅此而已！

现在，让我们将`currentStore={currentStoreCoordinates}`添加到我们的`StoreComponent`中，并添加到地图中以突出显示所选的商店。

至此，我们已经完成了自动完成部分！我们现在有一个全功能的商店定位器，它允许用户找到商店：

- 他们当前的位置附近，由于他们的 IP 地址和从页面加载
- 基于当前的`viewport`，每次地图移动或放大或缩小时都会更新
- 通过自动完成功能使用关键字搜索，根据商店名称或城市名称搜索商店
- 通过自动完成功能使用关键字搜索，搜索一个地点名称并查找附近的所有商店

## 添加 Twilio 短信体验

### 什么是 Twilio？

Twilio 是领先的 CPaaS（通信平台即服务）公司，由 Jeff Lawson 于 2008 年在旧金山创立。像 Deliveroo、优步、亚马逊 GetAround 这样的公司都是客户，所以你很可能在不知情的情况下使用了 Twilio 的服务。

他们为许多通信渠道提供服务，从短信、语音通话和推送通知，一直到完全可配置的企业呼叫中心。他们还通过收购 SendGrid 和 Segment 扩展到电子邮件和客户分析领域。

在这个项目中，我们将使用 SMS，原因有三：

- BOPIS 功能（在线购买，店内提货）通过短信接收店铺位置
- 缺货通知，因此只要产品有货，您就会收到一条短信
- 营销通知

### 创建您的帐户

让我们创建自己的账户，并获取账户 SID 和认证令牌。

![Twilio.com homepage](img/d382bb1e0bf77745bc4b3a8e2e82fbae.png)

到[Twilio.com](https://www.twilio.com/)点击[报名](https://www.twilio.com/try-twilio)。输入创建免费 Twilio 帐户所需的信息。

一旦你登录，你将登陆“控制台”，在那里你会找到两条关键信息：你的 Twilio 账户 SID 和 Auth Token。

![Twilio Dashboard - Account info](img/e829afb7d204e91cc9dae5c694aa563c.png)

我们将使用他们的无服务器功能（**功能**），而不是我们自己的后端。如果有一天你需要从你的服务器发送 API 请求到 Twilio，你知道在哪里可以找到它！

### 获得您的第一个电话号码并创建您的第一个短信请求

要发送短信（尤其是在美国和加拿大），您需要购买一个专用电话号码，对于其他国家，您可以在 Twilio 网站上查看[Twilio 的监管指南](https://www.twilio.com/guidelines/regulatory)

如果您想在法国发送手机短信，可以跳过这一步，因为购买一个法国电话号码很麻烦。这不是 Twilio 的错，而是 ARCEP（* *）规则的后果。* 你可以去“创建你的第一个短信服务”。对于法国，我们将使用阿尔法发送器，它将您的品牌标识为发送者—这是法国法律的要求。

![Twilio SMS preview](img/97b7125d6c0e0b702269ffae9433b1a7.png)

如需购买电话号码，请前往左侧栏，进入**电话号码 > 管理 > 购买电话号码**

![Twilio Dashboard - Sidebar](img/d4456855e906dbd46fba0bdbf745b939.png)

接下来，选择您想要购买电话号码的国家，然后点击购买。

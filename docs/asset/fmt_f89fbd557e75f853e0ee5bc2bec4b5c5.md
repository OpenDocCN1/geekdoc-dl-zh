
# 添加“随着地图移动而刷新”选项

当我们移动地图时，这个地图组件中需要的最后一个方法将用于细化地图标记！这是一个不言自明的方法。我们已经使用了之前在它的主体中调用的所有方法。

```ts
onMapInteraction(map: Map) {
    if (this.state.userInteractionEnabled) {
      const { refine } = this.props;

      refine({
        northEast: map.getBounds().getNorthEast(),
        southWest: map.getBounds().getSouthWest(),
      });
    }
  }
```

这里唯一的新参数是`userInteractionEnabled`布尔值，它根据我们接下来要添加的复选框而变化！

为了处理这个问题，并使我们的代码尽可能清晰，让我们在`MapComponent/`目录中创建一个新的组件。我们将再次称它为`SearchAsMoving`以保持我们的组件简单和愚蠢（KISS 方法论）。这是一个简单的`div`，带有一个文本和一个`input type="checkbox"`。

```tsx
interface ISearchAsMoving {
  checked: boolean,
  onChange: (checked: boolean) => void
}

const SearchAsMoving: React.FC<ISearchAsMoving> = ({checked, onChange}) => {
  return (
    <div>
      <input
        defaultChecked={checked}
        type={'checkbox'}
        onChange={(e) =>
          onChange(e.target.checked)
        }
      />
      Search when I move the map
    </div>
  )
}

export default SearchAsMoving
```

我们向这个方法传递两个属性，默认的检查状态（`checked`）和当我们改变复选框的状态时我们想要触发的方法。

我们现在可以将它添加到我们的地图中，在`<ReactMap>`组件下，我们会很好的！

```tsx
<SearchAsMoving 
    checked={this.state.userInteractionEnabled}   onChange={(userInteractionEnabled) => this.setState({userInteractionEnabled})}/>
```

完成后，让我们将`onMapInteraction`添加到地图中，让我们结束吧！

```tsx
<ReactMap
            ref={(e) => { this.map = e?.state.map; }}
            style={...}
            containerStyle={{...}}
            onMoveEnd={this.onMapInteraction}
>...
```

<https://res.cloudinary.com/hilnmyskv/image/upload/v1626774992/blogposts/store_locator_2021_map_preview.mp4>

<https://res.cloudinary.com/hilnmyskv/image/upload/v1626774992/blogposts/store_locator_2021_map_preview.webm>

## 让我们总结一下吧！

基于上周的工作：

*   我们首先使用`<InstantSearch>`和`<Hits>`包装器将数据添加到边列表中
*   我们已经用`<Configure>`组件改进了这个列表，并且我们传递了`aroundLatLngViaIP`以便得到我们周围的结果。
*   我们已经使用 Mapbox 创建了一个地图
*   我们已经使用`connectGeoSearch()` HOC 将其连接到 React InstantSearch 实例。
*   最后，我们添加了一个搜索，因为我移动地图复选框，以改善我们的 UX。

我们将在第 3 部分看到：

*   如何添加允许搜索位置的自动完成功能
*   如何使用 Twilio 在商店有产品时发送文本消息

注：今天会话的代码在 [Github 库](https://github.com/algolia-samples/store-locator-with-algolia-mapbox-twilio/tree/session-2-adding-instant-search-end)中。

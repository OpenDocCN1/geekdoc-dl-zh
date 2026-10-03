
# 默认编码所有分类列

```python
if self.cols is None:
    self.cols = [c for c in X if str(X[c].dtype) == 'object']
```

# 检查列是否在X中

```python
for col in self.cols:
    if col not in X:
        raise ValueError(f'列 `{col}` 不在X中')
```

# 分离lcols、ohecols和tcols

```python
if self.lcols is None:
    self.lcols = [c for c in self.cols if X[c].nunique() <= 2]
```

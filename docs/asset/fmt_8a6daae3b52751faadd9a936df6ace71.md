
* 添加形状：`page.new_shape()`
* 画线：`shape.draw_line()`
* 绘制矩形：`shape.draw_rect()`

# 第 3 部分—导出不同的格式

在本教程结束之前，我想花一些话对 PDF 的输出格式。

* **分割** PDF。
* **合并** PDF。
* **导出**成图像。

## 3.1 PDF 分割

有时，我们希望拆分整个文件，只提取页面的子集以供进一步处理。诀窍很简单。我们只需创建一个名为`new_f`的新 PDF 对象，并使用`insert_pdf`方法插入页面并保存它。

```
f = pymupdf.open(pdf_path)
new_f = pymupdf.open()
new_f.insert_pdf(f, from_page=0, to_page=1)
new_f.save("Modified Apple Annual Report 2021.pdf")
new_f.close()
f.close()
```

## 3.2 PDF 合并

当您需要合并两个不同的 PDF 时，可以很容易地应用类似的技巧。基本上，我们打开两个 PDF，然后将第二个插入第一个，并保存它。

```
pdf1_path = 'Apple Annual Report 2021.pdf'
pdf2_path = 'Apple Annual Report 2021.pdf'
f1 = pymupdf.open(pdf1_path)
f2 = pymupdf.open(pdf2_path)
f1.insert_pdf(f2)
f1.save("Modified Apple Annual Report 2021.pdf")
f1.close()
f2.close()
```

## 3.3 导出图像

最后，你们中的一些人可能有兴趣将 PDF 页面保存为图像。然后，您可以利用`get_pixmap()`功能将页面转换为像素地图对象，然后保存为 PNG。

```
f = pymupdf.open(pdf_path)
page = f.load_page(0)
pix = page.get_pixmap()
pix.save("page.png")
```

# 结论

关于使用 Python 处理 PDF 文件的 office 技巧到此结束。如果你有兴趣了解更多这类工作技巧，请给个赞并关注。请继续关注我的下一篇教程。=)

如果你觉得我的文章有用，请在我的 LinkedIn 页面上为我的技能背书，鼓励我写更多的文章。

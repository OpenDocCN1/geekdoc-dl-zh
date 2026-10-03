
`image, _ = dataset[image_id]`

`class_label = class_metadata[dataset.targets[image_id]]`

`tensor_image = ToTensor()(image)` # Convert PIL image to Torch Tensor

`axes[i].imshow(tensor_image.permute(1, 2, 0))` # Transpose tensor dimensions for visualization

`axes[i].set_title(f'ID: {image_id}, Class: {class_label}')`

`axes[i].axis('off')`

`plt.tight_layout()`

`plt.show()`

# Usage example:

`visualize_images_with_ids(response, cifar10_dataset)`

参考以下[图片](https://example.com/figure)

![](img/8c5db9dcea9b4051d30accd9accfa376_675_0.png)

图 11.7：来自 CIFAR 10 数据集的猫图片

```python
url = 'https://t3.ftcdn.net/jpg/00/20/13/60/240_F_20136083_gk0ppzak6UdK9PcDRgPdLjcuAdo7o1LK.jpg'

r = requests.get(url, stream=True)

query_image = Image.open(r.raw)

h.printmd("##### A sample image")

query_image.resize((125,125))
```

参考以下[图片](#)

![](img/8c5db9dcea9b4051d30accd9accfa376_676_0.png)

图 11.8：一架飞机的图片

```python
query_embedding = model(h.preprocess(query_image).unsqueeze(0)).tolist()

response = index.query(query_embedding, top_k=4, include_metadata=True)

#h.printmd(f"##### A sample response from Pinecone \n ===================\n \n")

h.printmd(f"python\n{response}\n")

response = response

def visualize_images_with_ids(response, dataset):

    fig, axes = plt.subplots(1, len(response['matches']), figsize=(12, 3))

    for i, match in enumerate(response['matches']):

        image_id = int(match['id'].split('.')[1])

        image, _ = dataset[image_id]

        class_label = class_metadata[dataset.targets[image_id]]

        tensor_image = ToTensor()(image) # Convert PIL image to Torch Tensor

        axes[i].imshow(tensor_image.permute(1, 2, 0)) # Transpose tensor dimensions for visualization

        axes[i].set_title(f'ID: {image_id}, Class: {class_label}')

        axes[i].axis('off')

    plt.tight_layout()

    plt.show()

# Usage example:

visualize_images_with_ids(response, cifar10_dataset)
```

参考以下[图片](#)

![](img/8c5db9dcea9b4051d30accd9accfa376_677_0.png)

图 11.9：来自 CIFAR 10 数据集的飞机图片

```python
visualize_images_with_ids(response, cifar10_dataset)
```

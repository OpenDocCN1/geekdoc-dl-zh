
# 混合维度卷积网络

```python
class MixedDimensionCNN(nn.Module):
    def __init__(self, in_channels, mid_channels,
                 out_channels):
        super(MixedDimensionCNN, self).__init__()
        # 使用共享权重处理每个2D切片
        self.slice_processing = nn.Sequential(
            nn.Conv2d(in_channels, mid_channels,
                      kernel_size=3, padding=1),
            nn.BatchNorm2d(mid_channels),
            nn.ReLU(),
            nn.Conv2d(mid_channels, mid_channels,
                      kernel_size=3, padding=1),
            nn.BatchNorm2d(mid_channels),
            nn.ReLU()
        )

        # 使用3D卷积处理生成的特征体
        self.volume_processing = nn.Sequential(
            nn.Conv3d(mid_channels, mid_channels,
                      kernel_size=3, padding=1),
            nn.BatchNorm3d(mid_channels),
            nn.ReLU(),
            nn.Conv3d(mid_channels, out_channels,
                      kernel_size=3, padding=1)
        )

    def forward(self, x):
        # x 形状：[batch, channels, depth, height, width]
        batch, channels, depth, height, width = x.shape

        # 使用2D CNN处理每个深度切片
        processed_slices = []
        for d in range(depth):
            slice_d = x[:, :, d, :, :]  # 提取2D切片
            processed_slice = self.slice_processing(slice_d)
            processed_slices.append(processed_slice.unsqueeze(2))  # 重新添加深度维度

        # 将处理后的切片组合回一个体
        volume = torch.cat(processed_slices, dim=2)

        # 对体应用3D卷积
        output = self.volume_processing(volume)

        return output
```

这种混合维度方法在计算效率方面可能带来哪些好处？通过先处理2D切片，我们可以在捕获3D关系之前，以更少的参数高效地提取特征，从而在模型容量和计算需求之间提供良好的平衡。

# 体数据的内存管理

处理体数据时，内存管理至关重要。即使是中等大小的3D体也可能消耗大量内存。梯度检查点、混合精度训练和精心设计的数据加载管道等技术对于有效训练3D CNN至关重要：

```python
class VolumetricDataset(torch.utils.data.Dataset):
    def __init__(self, data_dir, transform=None):
        self.data_dir = data_dir
        self.file_list = [f for f in os.listdir(data_dir)
                          if f.endswith('.h5')]
        self.transform = transform

    def __len__(self):
        return len(self.file_list)

    def __getitem__(self, idx):
        file_path = os.path.join(self.data_dir,
                                 self.file_list[idx])

        # 按需加载体数据以节省内存
        with h5py.File(file_path, 'r') as f:
            volume = f['volume_data'][:]
            label = f['label'][()]

        # 转换为张量
        volume_tensor = torch.from_numpy(volume).float()

        # 如果需要，添加通道维度
        if volume_tensor.dim() == 3:
            volume_tensor = volume_tensor.unsqueeze(0)

        # 应用任何变换
        if self.transform:
            volume_tensor = self.transform(volume_tensor)

        return volume_tensor, label
```

创建具有适当批量大小的数据加载器：

```python
dataset = VolumetricDataset('path/to/data')
dataloader = torch.utils.data.DataLoader(
    dataset,
    batch_size=4,  # 3D数据使用较小的批量大小
    shuffle=True,
    num_workers=4,
    pin_memory=True  # 加速数据传输到GPU
)
```

# 时空卷积

时空卷积对于时间演化很重要的物理应用特别有价值。在这种方法中，时间被视为第四维度，允许网络学习在空间和时间上演化的模式：

```python
class TemporalSpatialConvNet(nn.Module):
    def __init__(self, in_channels, out_channels):
        super(TemporalSpatialConvNet, self).__init__()

        # 首先进行空间卷积（3D）
        self.spatial_conv = nn.Sequential(
            nn.Conv3d(in_channels, 32, kernel_size=3, padding=1),
            nn.BatchNorm3d(32),
            nn.ReLU(),
            nn.MaxPool3d(kernel_size=2)
        )

        # 时间卷积（将输出特征视为通道）
        self.temporal_conv = nn.Sequential(
            nn.Conv2d(32 * 8, 64, kernel_size=3,
                      padding=1),  # 8 是时间步长
            nn.BatchNorm2d(64),
            nn.ReLU()
        )

        # 最终分类层
        self.classifier = nn.Sequential(
            nn.AdaptiveAvgPool2d(1),
            nn.Flatten(),
            nn.Linear(64, out_channels)
        )

    def forward(self, x):
        # x 形状：[batch, channels, time, depth, height, width]
        batch, channels, time, depth, height, width = x.shape

        # 使用空间3D CNN处理每个时间步
        spatial_features = []
        for t in range(time):
            features = self.spatial_conv(x[:, :, t])
            spatial_features.append(features)

        # 重塑并沿通道维度连接特征
        # [batch, channels, depth, height, width] -> [batch, channels*time, height, width]
        concatenated = torch.cat([f.flatten(1, 2) for f in spatial_features], dim=1)

        # 应用时间卷积
        temporal_features = self.temporal_conv(concatenated)

        # 分类
        output = self.classifier(temporal_features)

        return output
```

这种时空方法如何有益于分析湍流或加速器中粒子演化等系统？通过整合空间和时间模式，这些网络可以识别出纯空间分析会遗漏的动态结构。

# 多分辨率处理

多分辨率处理是物理应用的另一项重要技术。物理系统通常在不同尺度上表现出模式，从细粒度细节到大尺度结构。多分辨率方法允许网络高效地捕获这些模式：

```python
class MultiResolution3DCNN(nn.Module):
    def __init__(self, in_channels, out_channels):
        super(MultiResolution3DCNN, self).__init__()

        # 高分辨率路径（精细细节）
        self.high_res_path = nn.Sequential(
            nn.Conv3d(in_channels, 16, kernel_size=3, padding=1),
            nn.BatchNorm3d(16),
            nn.ReLU()
        )

        # 中分辨率路径
        self.mid_res_path = nn.Sequential(
            nn.AvgPool3d(kernel_size=2),
            nn.Conv3d(in_channels, 32, kernel_size=3, padding=1),
            nn.BatchNorm3d(32),
            nn.ReLU(),
            nn.Upsample(scale_factor=2, mode='trilinear', align_corners=False)
        )

        # 低分辨率路径（大尺度结构）
        self.low_res_path = nn.Sequential(
            nn.AvgPool3d(kernel_size=4),
            nn.Conv3d(in_channels, 64, kernel_size=3, padding=1),
            nn.BatchNorm3d(64),
            nn.ReLU(),
```

# 三维特征可视化

可视化卷积神经网络（CNN）学习到的三维特征具有挑战性，但对于解释网络所学内容至关重要。体积渲染、等值面提取和特征归因等技术有助于研究人员理解网络如何处理体数据：

```python
def visualize_3d_activations(model, input_volume, layer_index):
    """
    Visualize activations of a specific 3D CNN layer.

    Args:
        model: Trained 3D CNN model
        input_volume: Input volume to process
        layer_index: Index of the layer to visualize
    """
    # Register hook to capture activations
    activations = {}

    def hook_fn(module, input, output):
        activations['features'] = output.detach().cpu().numpy()

    # Get the target layer
    layers = list(model.children())
    target_layer = layers[layer_index]
    handle = target_layer.register_forward_hook(hook_fn)

    # Forward pass
    with torch.no_grad():
        model(input_volume)

    # Remove hook
    handle.remove()

    # Get activation volume
    activation_volume = activations['features']

    # Plot some feature maps (example for matplotlib)
    fig, axes = plt.subplots(4, 4, figsize=(12, 12))

    for i, ax in enumerate(axes.flat):
        if i < activation_volume.shape[1]:  # Show up to 16 feature maps
            # Take middle slice of the depth dimension
            depth_mid = activation_volume.shape[2] // 2
            feature_slice = activation_volume[0, i, depth_mid, :, :]
            
            ax.imshow(feature_slice, cmap='viridis')
            ax.set_title(f'Filter {i+1}')
            ax.axis('off')

    plt.tight_layout()
    plt.show()

    # 3D visualization (requires additional libraries like
    # mayavi or plotly)
    # Example with plotly for one feature map
    import plotly.graph_objects as go

    # Choose a feature map to visualize
    feature_idx = 0
    feature_volume = activation_volume[0, feature_idx]

    # Create isosurface
    fig = go.Figure(data=go.Isosurface(
        x=np.arange(feature_volume.shape[0]),
        y=np.arange(feature_volume.shape[1]),
        z=np.arange(feature_volume.shape[2]),
        value=feature_volume,
        isomin=feature_volume.mean(),
        isomax=feature_volume.max(),
        opacity=0.6,
        surface_count=3,
        colorscale='Viridis'
    ))

    fig.update_layout(
        scene=dict(
            xaxis=dict(showticklabels=False),
            yaxis=dict(showticklabels=False),
            zaxis=dict(showticklabels=False)
        ),
        margin=dict(l=0, r=0, b=0, t=0)
    )

    fig.show()
```

# 计算资源需求

训练三维CNN需要大量的计算资源。具有高内存容量和张量核心的现代GPU对于高效训练至关重要。对于大型模型和数据集，跨多个GPU或节点的分布式训练也可能是必要的。

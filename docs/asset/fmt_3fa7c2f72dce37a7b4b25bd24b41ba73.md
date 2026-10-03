
#### 物理一致性检查

计算`mass_squared = detector_data['energy_deposition']**2 - detector_data['momentum']**2`，用于检查已知粒子（如电子）的物理一致性：

```python
#### Check physical consistency
mass_squared = detector_data['energy_deposition']**2 - detector_data['momentum']**2
##### For particles we know (like electrons), enforce consistency
electron_mask = detector_data['particle_id'] == 'electron'
expected_mass = 0.000511  # GeV/c^2
tolerance = 0.0001  # Acceptable measurement error
```

标记不一致的测量结果：

```python
##### Flag inconsistent measurements
inconsistent = electron_mask & (np.abs(mass_squared - expected_mass**2) > tolerance)
print(f"Found {inconsistent.sum()} physically inconsistent electron measurements")
```

通过调整动量以维持`E^2 = p^2 + m^2`关系进行修正：

```python
##### Correct by adjusting momentum to maintain E^2 = p^2 + m^2
detector_data.loc[inconsistent, 'momentum'] = np.sqrt(
```

### 降维

降维有助于处理高维物理数据。主成分分析（PCA）适用于线性关系，而t-SNE或UMAP可以揭示复杂的非线性模式：

```python
from sklearn.decomposition import PCA
from sklearn.manifold import TSNE
import umap
```

选择用于降维的特征：

```python
#### 选择用于降维的特征
features = ['energy_deposition', 'momentum', 'theta', 'phi',
            'track_length', 'shower_width', 'hit_density', 'cluster_size']
X = detector_data[features].values
```

使用PCA进行线性降维：

```python
#### 用于线性降维的PCA
pca = PCA(n_components=3)
X_pca = pca.fit_transform(X)
print(f"Explained variance ratio: {pca.explained_variance_ratio_}")
```

使用UMAP处理非线性模式（对于物理数据通常优于t-SNE）：

```python
#### 用于非线性模式的UMAP（对于物理数据通常优于t-SNE）
reducer = umap.UMAP(n_neighbors=15, min_dist=0.1, n_components=3)
X_umap = reducer.fit_transform(X)
```

可视化以检查是否存在物理聚类：

```python
#### 可视化以检查是否存在物理聚类
fig = plt.figure(figsize=(12, 5))
ax1 = fig.add_subplot(121, projection='3d')
ax1.scatter(X_pca[:, 0], X_pca[:, 1], X_pca[:, 2],
            c=detector_data['particle_id'].astype('category').cat.codes)
ax1.set_title('PCA降维')
```

```python
ax2 = fig.add_subplot(122, projection='3d')
ax2.scatter(X_umap[:, 0], X_umap[:, 1], X_umap[:, 2],
            c=detector_data['particle_id'].astype('category').cat.codes)
ax2.set_title('UMAP降维')
plt.show()
```

### 数据增强

数据增强策略可以人为地增加数据集大小，帮助神经网络更好地泛化。对于物理学，增强必须保持底层物理定律不变：

```python
#### 保持物理规律的增强
def augment_physics_data(data, n_augmentations=1):
    augmented_data = []
    for _ in range(n_augmentations):
        # 创建原始数据的副本
        aug_sample = data.copy()

        # 应用探测器分辨率展宽（与测量值成比例的高斯噪声）
        momentum_resolution = 0.02  # 2% 分辨率
        aug_sample['momentum'] *= np.random.normal(1, momentum_resolution, size=len(data))

        # 应用校准变化
        energy_calib_variation = 0.01  # 1% 变化
        aug_sample['energy_deposition'] *= np.random.normal(1, energy_calib_variation, size=len(data))

        # 应用方位角（循环变量）的旋转
        phi_rotation = np.random.uniform(0, 2*np.pi)
        aug_sample['phi'] = (aug_sample['phi'] + phi_rotation) % (2*np.pi)

        # 保持物理一致性
        # 对于相对论性粒子，确保 E^2 = p^2 + m^2
        mask = aug_sample['particle_id'] != 'photon'  # 除光子外所有粒子都有质量
        mass = np.sqrt(aug_sample.loc[mask, 'energy_deposition']**2 - aug_sample.loc[mask, 'momentum']**2)
        # 确保增强后质量仍然是物理的
        aug_sample.loc[mask, 'energy_deposition'] = np.sqrt(aug_sample.loc[mask, 'momentum']**2 + mass**2)

        augmented_data.append(aug_sample)

    return pd.concat([data] + augmented_data, ignore_index=True)
```

应用增强：

```python
#### 应用增强
augmented_detector_data = augment_physics_data(detector_data, n_augmentations=2)
print(f"Original data size: {len(detector_data)}, Augmented data size: {len(augmented_detector_data)}")
```

### 时间对齐

时间对齐对于物理学中的时间序列数据至关重要。考虑一个记录多个信号的中微子探测器：

```python
#### 多探测器实验的时间对齐
def align_detector_signals(detectors_data, reference_detector='detector1'):
    aligned_data = {}

    # 获取参考时间戳
    ref_times = detectors_data[reference_detector]['timestamp']

    for detector_name, detector_data in detectors_data.items():
        if detector_name == reference_detector:
            aligned_data[detector_name] = detector_data
            continue

        # 根据探测器位置计算传播延迟
        detector_distance = np.linalg.norm(
            np.array(detector_data['position']) -
            np.array(detectors_data[reference_detector]['position'])
        )

        # 信号传播速度（例如，光子的光速）
        propagation_speed = 299792458  # m/s
        expected_delay = detector_distance / propagation_speed

        # 应用校正
        corrected_times = detector_data['timestamp'] - expected_delay

        # 插值以匹配参考时间戳
        from scipy.interpolate import interp1d

        # 为每种测量类型创建插值函数
        aligned_measurements = {}
        for column in detector_data.keys():
            if column not in ['timestamp', 'position']:
                f = interp1d(corrected_times, detector_data[column],
                             bounds_error=False, fill_value='extrapolate')
                aligned_measurements[column] = f(ref_times)

        aligned_measurements['timestamp'] = ref_times
        aligned_data[detector_name] = aligned_measurements

    return aligned_data
```

### 空间配准

空间配准用于对齐来自不同来源的成像数据或校准探测器位置：

```python
#### 探测器成像的空间配准
def register_detector_images(reference_image, moving_image,
    pixel_size=1.0):
    from skimage.registration import phase_cross_correlation
    from scipy.ndimage import shift

    # 查找图像之间的偏移
    shift_vector, error, diffphase = \
        phase_cross_correlation(reference_image, moving_image)

    # 将偏移转换为物理单位
    physical_shift = shift_vector * pixel_size
    print(f"Detected shift: {physical_shift} mm")

    # 应用偏移以对齐图像
    registered_image = shift(moving_image, shift_vector)

    # 计算配准质量指标
    from skimage.metrics import structural_similarity as ssim
    similarity = ssim(reference_image, registered_image)
    print(f"Image similarity after registration: {similarity:.3f}")

    return registered_image, physical_shift
```

### 质量控制

质量控制指标确保数据适合分析。我们可以为物理数据集实现自动化检查：

```python
def physics_data_quality_check(data, expected_ranges,
    required_columns):
    """
    对物理数据集执行质量检查

    参数：
    - data: 包含物理测量值的DataFrame
    - expected_ranges: 将列名映射到（最小值，最大值）预期值的字典
    - required_columns: 必须存在的列列表

    返回：
    - quality_report: 包含质量指标的字典
    """
    quality_report = {
        'missing_columns': [],
        'out_of_range_counts': {},
        'completeness': {},
        'physical_consistency': True
    }

    # 检查必需的列
    for column in required_columns:
        if column not in data.columns:
            quality_report['missing_columns'].append(column)

    if quality_report['missing_columns']:
        return quality_report

    # 检查值范围和完整性
    for column, (min_val, max_val) in expected_ranges.items():
        if column in data.columns:
            # 统计超出范围的值
            out_of_range = ((data[column] < min_val) | (data[column] > max_val)).sum()
            quality_report['out_of_range_counts'][column] = out_of_range

            # 计算完整性
            completeness = 1.0 - (data[column].isnull().sum() / len(data))
            quality_report['completeness'][column] = completeness

    # 物理一致性检查
    # 示例：对于有质量粒子，能量应始终 >= 动量
    if 'energy_deposition' in data.columns and 'momentum' in data.columns:
        massive_particles = data['particle_id'] != 'photon'
        inconsistent = massive_particles & (data['energy_deposition'] < data['momentum'])
        if inconsistent.any():
            quality_report['physical_consistency'] = False
            quality_report['inconsistent_records'] = inconsistent.sum()

    return quality_report
```

### 自动化预处理流水线

构建自动化预处理流水线可确保可重复性和一致性：

```python
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import StandardScaler, FunctionTransformer

#### 定义自定义转换函数
def log_transform(X):
```

### 物理数据的可视化技术

在物理学研究中，数据可视化是连接抽象数值分析与人类理解的关键桥梁。本节探讨一系列多样化的可视化技术，这些技术对于有效传达物理数据至关重要，涵盖从基础绘图到高级交互式可视化。优秀的可视化不仅呈现结果——它们还能揭示模式、突出异常并引导进一步研究。现代可视化工具已彻底改变了物理学家解读复杂数据集的方式，使得从海量实验输出和模拟结果中提取有意义的见解成为可能。随着物理问题在复杂性和维度上的增长，掌握这些可视化方法对于分析和向同行及更广泛科学界传达发现变得日益重要。

物理学中的科学可视化要求精确和清晰。`Matplotlib`是大多数基于`Python`的科学绘图需求的基础。这个功能强大的库提供了对绘图元素的全面控制，同时保持相对简洁的语法。从基础绘图开始：

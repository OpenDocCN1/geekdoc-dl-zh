
# Import necessary libraries

```python
import os
import copy
import pandas as pd
import random
import numpy as np
from sklearn.model_selection import train_test_split
import torch
from torchvision import transforms, models
from torch.utils.data import DataLoader
import torch.nn as nn
import torch.optim as optim
from sklearn.metrics import accuracy_score
import matplotlib.pyplot as plt
from PIL import Image
from sklearn.preprocessing import LabelEncoder
```

# Set random seeds for reproducibility

```python
random_seed = 99
torch.manual_seed(random_seed)
torch.cuda.manual_seed(random_seed)
np.random.seed(random_seed)
random.seed(random_seed)
```

# Data Preparation

## Directory path

```python
base_path = '/Users/adityadeshmukh/Desktop/RJSC'
```

## Alloy folders

```python
alloy_folders = {
    'hr_alloys20220208': 'hr',
    'CPJ_alloys': 'cpj',
    'P92 OTHER': 'p92'
}
```

## Creating a dataframe

```python
data = {'alloy': [], 'image': [], 'alloy type': []}
```

## Looping through each main folder and its subfolders

```python
for folder, alloy in alloy_folders.items():
    folder_path = os.path.join(base_path, folder)
    for subfolder in os.listdir(folder_path):
        subfolder_path = os.path.join(folder_path, subfolder)
        if os.path.isdir(subfolder_path):
            for file in os.listdir(subfolder_path):
                if file.endswith('.bmp'):
                    file_path = os.path.join(subfolder_path, file)
                    data['alloy'].append(alloy)
                    data['image'].append(file_path)
                    data['alloy type'].append(subfolder)
```

## Converting to pandas DataFrame

```python
df = pd.DataFrame(data)
print(df.head())
```

## Label Encoding: Convert string labels to numerical labels (which is what the model expects)

```python
label_encoder = LabelEncoder()
df['alloy type'] = label_encoder.fit_transform(df['alloy type'])
```

## Splitting data

The first line splits data into training:test sets in the ratio 70:30. The second line splits the test set into two halves: validation set and test set. So that ultimately we have train:valid:test = 70:15:15.

```python
train_df, test_df = train_test_split(df, test_size=0.3, stratify=df['alloy type'], random_state=random_seed)
val_df, test_df = train_test_split(test_df, test_size=0.5, stratify=test_df['alloy type'], random_state=random_seed)
```

## Data augmentation and normalization

Two different sets of transformations are necessary because data augmentation transformations only apply to the training set, not test and validation.

```python
data_transforms = {
    'train': transforms.Compose([
        transforms.ToTensor(),
        # Crop the top and bottom 25 pixels to remove miscellaneous SEM annotations
        transforms.Lambda(lambda x: x[:, 25:-25, :]),
        # Randomly crop and resize images to 224x224 (required for pre-trained models)
        transforms.RandomResizedCrop(224),
        # Randomly apply horizontal flipping and rotation for data augmentation:
        # Each time an image is loaded during training, the DataLoader applies the transformations randomly.
        # Essentially, this means the model sees slightly different versions of the training images throughout
        # the training process, which helps it generalize better by learning from a more diverse set of data
        # representations.
        transforms.RandomHorizontalFlip(),
        transforms.RandomRotation(15),
        # Normalize images based on pre-defined mean and standard deviation of ImageNet dataset
        transforms.Normalize([0.485, 0.456, 0.406], [0.229, 0.224, 0.225])
    ]),
    'val': transforms.Compose([
        transforms.ToTensor(),
        transforms.Lambda(lambda x: x[:, 25:-25, :]),
        transforms.Resize((224, 224)),
        transforms.Normalize([0.485, 0.456, 0.406], [0.229, 0.224, 0.225])
    ]),
}
```

## Custom dataset class to load images and apply transformations

```python
class SteelDataset(torch.utils.data.Dataset):
    def __init__(self, dataframe, transform=None):
        self.dataframe = dataframe
        self.transform = transform

    def __len__(self):
        return len(self.dataframe)

    def __getitem__(self, idx):
        img_name = self.dataframe.iloc[idx, 1]
        image = Image.open(img_name)
        label = self.dataframe.iloc[idx, 2]
        if self.transform:
            image = self.transform(image)
        return image, label
```

## Datasets

```python
train_dataset = SteelDataset(train_df, transform=data_transforms['train'])
val_dataset = SteelDataset(val_df, transform=data_transforms['val'])
test_dataset = SteelDataset(test_df, transform=data_transforms['val'])
```

## DataLoaders in PyTorch are iterators that enable efficient loading of data during the training, validation, and testing phases of a machine learning model.

```python
batch_size = 32
train_loader = DataLoader(train_dataset, batch_size=batch_size,
                         shuffle=True, worker_init_fn=lambda _: np.random.seed(random_seed))
val_loader = DataLoader(val_dataset, batch_size=batch_size,
                       worker_init_fn=lambda _: np.random.seed(random_seed))
test_loader = DataLoader(test_dataset, batch_size=batch_size,
                        worker_init_fn=lambda _: np.random.seed(random_seed))
```

## Device configuration

If your device has a GPU, it needs to be declared explicitly. For MacBooks, the GPU is `mps`. If you use Windows or Linux, you should try `cuda` instead.

```python
device = torch.device("mps" if torch.backends.mps.is_available() else "cpu")
```

## Load and modify pretrained models

```python
def load_model(model_name, num_classes):
    if model_name == "resnet":
        # When pretrained=True, it means that the model is
        # initialized with weights that have already been learned.
        model = models.resnet50(pretrained=True)
        # This line extracts the number of input features to
        # the last fully connected layer (fc)
        num_ftrs = model.fc.in_features
        # This line replaces the last fc with a new fc
        # tailored for our task by setting its output to number
        # of classes, or number of steel alloys.
        model.fc = nn.Linear(num_ftrs, num_classes)
    elif model_name == "densenet":
        model = models.densenet121(pretrained=True)
        num_ftrs = model.classifier.in_features
        model.classifier = nn.Linear(num_ftrs, num_classes)
    return model
```

## Number of classes

```python
num_classes = len(df['alloy type'].unique())
```

## Load models

```python
resnet = load_model("resnet", num_classes).to(device)
densenet = load_model("densenet", num_classes).to(device)

torch.manual_seed(random_seed)
torch.cuda.manual_seed(random_seed)
```

# Loss and optimizer

损失函数量化了模型预测与训练数据中标签的匹配程度。优化器（此处为随机梯度下降）是一种算法，用于在训练过程中调整神经网络的参数（权重和偏置），以最小化损失。

```python
criterion = nn.CrossEntropyLoss()

# Momentum is generally set to 0.9. LR, the learning rate, will be tuned.
optimizer_resnet = optim.SGD(resnet.parameters(), lr=0.001, momentum=0.9)
optimizer_densenet = optim.SGD(densenet.parameters(), lr=0.001, momentum=0.9)
```

## Learning rate scheduler

LR is tuned in this way: if the loss plateaus for 5 epochs (iterations), LR is reduced by a factor of 0.1.

```python
scheduler_resnet = optim.lr_scheduler.ReduceLROnPlateau(
    optimizer_resnet, 'min', factor=0.1, patience=5, verbose=True)
scheduler_densenet = optim.lr_scheduler.ReduceLROnPlateau(
    optimizer_densenet, 'min', factor=0.1, patience=5, verbose=True)
```

# 训练函数

在机器学习中，数据以数据加载器的形式输入模型，进行多次迭代，称为训练周期。在每个训练周期中，模型尝试学习能使训练损失最小化的最优权重。该模型随后在验证周期中使用验证数据进行评估。通过调整超参数以获得更低的验证损失。每个周期的准确率也会被记录。最终返回具有最佳验证准确率的模型，以及完整的训练损失、训练准确率、验证损失和验证准确率历史记录。

```python
def train_model(model, dataloaders, criterion, optimizer, scheduler, num_epochs=25):
    best_acc = 0.0
    # Initialize arrays to store metrics
    train_losses, val_losses, train_accs, val_accs = [], [], [], []

    for epoch in range(num_epochs):
```

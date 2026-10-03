
`axs[i, 0].set_title("图像")`

```
for j in range(3):
    pred_mask = output[:, :, j] > 0.5
    true_class_mask = true_mask[:, :, j]
    overlay = np.zeros((*true_class_mask.shape, 3), dtype=np.uint8)
    #print("pred_mask :", pred_mask.shape)
    #print("true_class_Mask: ", true_class_mask.shape)
    true_positives = (pred_mask == 1) & (true_class_mask == 1)
    true_negatives = (pred_mask == 0) & (true_class_mask == 0)
    false_positives = (pred_mask == 1) & (true_class_mask == 0)
    false_negatives = (pred_mask == 0) & (true_class_mask == 1)
    overlay[true_positives] = [255, 255, 255]  # 白色
    overlay[true_negatives] = [0, 0, 0]        # 黑色
    overlay[false_positives] = [0, 0, 255]     # 蓝色
    overlay[false_negatives] = [255, 105, 180] # 粉色
    axs[i, j + 1].imshow(overlay)
    axs[i, j + 1].set_title(f"掩码 {j+1} 叠加图")
```

```
for j in range(4):
    axs[i, j].axis('off')
```

```
white_patch = mpatches.Patch(color='white', label='真正例')
black_patch = mpatches.Patch(color='black', label='真负例')
blue_patch = mpatches.Patch(color='blue', label='假正例')
pink_patch = mpatches.Patch(color='pink', label='假负例')
plt.legend(handles=[white_patch, black_patch, blue_patch, pink_patch], loc='upper right')
plt.tight_layout()
plt.show()
```

## 使用方法

### 250个epoch，耐心值 = 30，从未触发早停

`model.load_state_dict(torch.load('model_checkpoint_epoch_250.pth'))`

### 在测试集上评估模型

`test_loss, test_iou = evaluate_model(model, test_loader, criterion, device)`

### 可视化预测和准确率

```
#visualize_predictions(model, test_dataset, device, num_samples=4)
visualize_prediction_accuracy(model, test_dataset, device, num_samples=4)
```

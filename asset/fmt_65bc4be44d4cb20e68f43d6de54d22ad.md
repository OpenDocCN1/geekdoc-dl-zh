
```python
print('Epoch {}/{}'.format(epoch, num_epochs - 1))

print('-' * 10)

# Each epoch has a training and validation phase

for phase in ['train', 'val']:

    if phase == 'train':

        model.train()  # Set model to training mode. Here weights are learned.

    else:

        model.eval()   # Set model to evaluate mode. Here we only use the learned weights to make predictions.

    running_loss = 0.0

    running_corrects = 0

    # Iterate over data

    for inputs, labels in dataloaders[phase]:

        inputs = inputs.to(device)

        labels = labels.to(device)

        # Zero the parameter gradients

        optimizer.zero_grad()

        # Forward

        with torch.set_grad_enabled(phase == 'train'):

            outputs = model(inputs)

            _, preds = torch.max(outputs, 1)

            loss = criterion(outputs, labels)

            # Backward + optimize only if in training phase

            if phase == 'train':

                loss.backward()

                optimizer.step()

        # Statistics

        running_loss += loss.item() * inputs.size(0)

        running_corrects += torch.sum(preds == labels.data)

    epoch_loss = running_loss / len(dataloaders[phase].dataset)

    epoch_acc = running_corrects.float() / len(dataloaders[phase].dataset)

    # Record metrics

    if phase == 'train':

        train_losses.append(epoch_loss)

        train_accs.append(epoch_acc.item())

    else:

        val_losses.append(epoch_loss)

        val_accs.append(epoch_acc.item())

        scheduler.step(epoch_loss)  # Adjust learning rate based on validation loss

    print('{} Loss: {:.4f} Acc: {:.4f}'.format(phase, epoch_loss, epoch_acc))

    # Deep copy the best-performing model

    if phase == 'val' and epoch_acc > best_acc:

        best_acc = epoch_acc

        best_model_wts = copy.deepcopy(model.state_dict())

print()

print('Best val Acc: {:4f}'.format(best_acc))

# Load best model weights

model.load_state_dict(best_model_wts)

return model, train_losses, val_losses, train_accs, val_accs
```

```python
#### this function plots train_losses, val_losses and train_accs, val_accs in two graphs.

def plot_performance(train_losses, val_losses, train_accs, val_accs, file_name):

    np.random.seed(random_seed)

    plt.figure(figsize=(12, 5))

    plt.subplot(1, 2, 1)

    plt.plot(train_losses, label='Training loss')

    plt.plot(val_losses, label='Validation loss')

    plt.title('Training and Validation Loss')

    plt.xlabel('Epochs')

    plt.ylabel('Loss')

    plt.legend()

    plt.subplot(1, 2, 2)

    plt.plot(train_accs, label='Training accuracy')

    plt.plot(val_accs, label='Validation accuracy')

    plt.title('Training and Validation Accuracy')

    plt.xlabel('Epochs')

    plt.ylabel('Accuracy')

    plt.legend()

    plt.savefig(file_name)
```

```python
#### Train models

dataloaders = {'train': train_loader, 'val': val_loader}

print('\n RESNET-50_______________________________ \n')

resnet, resnet_train_loss, resnet_val_loss, resnet_train_acc, resnet_val_acc = train_model(resnet, dataloaders, criterion, optimizer_resnet, scheduler_resnet, num_epochs=500)

print('\n DENSENET-121_______________________________ \n')

densenet, densenet_train_loss, densenet_val_loss, densenet_train_acc, densenet_val_acc = train_model(densenet, dataloaders, criterion, optimizer_densenet, scheduler_densenet, num_epochs=500)

torch.save(resnet.state_dict(), 'resnet_model.pth')

torch.save(densenet.state_dict(), 'densenet_model.pth')
```

### 集成

我们对两个模型的输出取平均值，并使用此平均输出进行预测。

```python
class AveragingEnsemble(nn.Module):

    def __init__(self, modelA, modelB):

        super(AveragingEnsemble, self).__init__()

        self.modelA = modelA

        self.modelB = modelB

    def forward(self, x):

        # Get predictions from both models

        outputA = self.modelA(x)

        outputB = self.modelB(x)

        # Average the predictions

        average_output = (outputA + outputB) / 2

        return average_output

ensemble_model = AveragingEnsemble(resnet, densenet)
```

```python
#### Evaluate Ensemble

def evaluate_model(model, dataloader):

    model.eval()

    all_preds = []

    all_labels = []

    with torch.no_grad():

        for inputs, labels in dataloader:

            inputs = inputs.to(device)

            labels = labels.to(device)

            outputs = model(inputs)

            _, preds = torch.max(outputs, 1)

            all_preds.extend(preds.tolist())

            all_labels.extend(labels.tolist())

    accuracy = accuracy_score(all_labels, all_preds)

    return accuracy

test_accuracy = evaluate_model(ensemble_model, test_loader)

print('Test Accuracy of Ensemble: {:.4f}%'.format(test_accuracy * 100))

#### Plotting functions

plot_performance(resnet_train_loss, resnet_val_loss, resnet_train_acc, resnet_val_acc, "res1.png")

plot_performance(densenet_train_loss, densenet_val_loss, densenet_train_acc, densenet_val_acc, "res2.png")
```

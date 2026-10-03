
### 渲染过程

```py
render = bpy.context.scene.render
scale = render.resolution_percentage / 100

FILE_NAME = "Space Monkey.png"
FILE_PATH = "D:\\Cool Projects\\Paperspace\\3-D Models\\Space Monkey.png"

# Save Previous Path
previous_path = bpy.context.scene.render.filepath

# Render Image
bpy.context.scene.render.filepath = FILE_PATH
bpy.ops.render.render(write_still=True)

# Restore Previous Path
bpy.context.scene.render.filepath = previous_path
```

随着猴子网格的渲染图像与宇宙背景的保存过程的完成，我们可以继续本文的下一部分，在这里我们将了解如何将纹理部署到我们的 3-D 模型。与添加所需的背景相比，这个过程和步骤更简单，使用 Blender 只需更少的步骤，或者使用 Python 只需更少的代码行就可以完成。

---

## 使用 Blender 向您的三维模型添加纹理

![](img/d8ca7cba75d1cdaa2a33f599ec50574b.png)

Photo by [Ashkan Forouzani](https://unsplash.com/@ashkfor121?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText) on [Unsplash](https://unsplash.com/s/photos/background-texture?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText)

在了解了如何使用 Blender 中的工具包和 Blender 中的 Python 脚本来实现任何类型的网格的背景之后，我们现在将看看如何向相应的网格（或对象）添加一些纹理。下载上面的图片，标注为`background.jpg`（或者`texture.jpg`）。第一步是删除搅拌机屏幕中的默认立方体，并添加猴子网格。一旦这一步完成，选择猴子对象，并转到搅拌机屏幕右侧的材质属性。如果你感到困惑，请查看下图。

![](img/cb50017871f8c737ec8d445a17bdcb84.png)

点击新建按钮图标创建一个新的物料。一旦这种新材料被添加，是时候设置表面。我们将坚持默认的原则性 BSDF 着色器选择。对于这个特定的任务，有几个选项可用，但我们选择有原则的 BSDF 着色器，因为它将多个层合并到一个易于使用的节点中。虽然有许多其他选择和参数，你可以设置执行添加纹理的行动，我们将只侧重于添加我们想要的背景，而不改变任何其他属性。

![](img/034a826cee76fdd95ad56a44fac8beb7.png)

一旦你点击图像纹理选项，你会发现在基色下有三个新的选项。这三个可用选项是浏览要链接的图像、创建新图像或打开图像。因为我们已经下载了想要添加到猴子网格的纹理，我们将选择打开选项。一旦你点击了打开图标按钮，你可以浏览你的文件夹，直到你找到合适的目录，在那里你已经存储了你的纹理图像。一旦你选择了纹理图像，我们几乎所有的步骤都完成了。将实体对象的视口着色更改为渲染状态，您可以在对象上看到导入的纹理。让我们也了解如何在 Python 脚本的帮助下执行这些操作。下面是纹理物体的最终视图。

![](img/15fd308d747e7ca6d374b21fcc4671ab.png)

---

## 使用 Python 在 Blender 中添加纹理

既然我们已经看完了用 Blender 给你想要的网格或者物体添加纹理是多么简单，让我们也来分析一下如何用 Python 编程来执行同样的任务。一些初始步骤将保持类似于添加背景，例如导入库，添加猴子网格，相应地调整相机，并保存渲染图像。添加所需纹理并将其分配给对象的概念是我们将更多关注的主要目标。因此，这两个概念将优先于其他概念。让我们开始编码添加纹理到各自的对象。

### 导入基本库

我们的主要进口商品将和以前讨论的一样。有关更多信息，请参考前面的添加背景部分或前面的介绍文章。

```py
import bpy
from bpy import context, data, ops
import math
```

### 添加猴子网格

接下来，我们将确保删除 Blender 中提供的默认立方体，并用猴子网格替换它，猴子网格将放置在 Blender 文件中心的`(0, 0, 0)`位置。

```py
#  Remove The Default Cude Object
# bpy.ops.object.delete(use_global=False)

for o in bpy.context.scene.objects:
    if o.name == "Cube":
        bpy.ops.object.delete(use_global=False)

# Import the monkey mesh
bpy.ops.mesh.primitive_monkey_add(location = (0, 0, 0))
```

### 定位摄像机

然后，我们将继续放置相机，使其跟踪猴子网格的中心空间。我们将改变位置和旋转轴，如下面的代码块所示。这些值是近似确定的，用户可以随意试验。此外，另一个需要注意的要点是，您也可以更改猴子网格的位置。或者你可以选择不做任何改变。

```py
# Adjust Camera Locations
cam = bpy.context.scene.camera

# Locations
cam .location.x = -0.71
cam .location.y = -12
cam .location.z = 5.5

# Rotations
cam .rotation_euler[0] = math.radians(64)
cam .rotation_euler[1] = math.radians(-0)
cam .rotation_euler[2] = math.radians(-3)
```

### 添加纹理

随着我们的主要步骤完成，我们终于可以继续添加所需的纹理到选定的网格。请注意，您也可以根据自己的需要添加任意颜色。然而，我们将集中在添加下载的纹理到我们的网格对象。第一步是创建一个新的材质，为下面的材质提供一个名称，并将其存储在一个变量中。对于这个变量，我们将把节点的使用指定为 True。现在，我们可以访问这个变量的众多节点，我们将设置我们的树节点与原则性的 BSDF 着色器选择。对于这个特定的任务，有几个选项可用，但我们选择有原则的 BSDF 着色器，因为它将多个层合并到一个易于使用的节点中。然后，我们将包含位置的路径添加到存储的纹理图像中。最后一步是将输入节点与存储纹理图像的最终输出链接相链接，并确保我们的上下文对象被设置为活动的。

```py
# Adding the texture
mat = bpy.data.materials.new(name="New_Mat")
mat.use_nodes = True
bsdf = mat.node_tree.nodes["Principled BSDF"]
texImage = mat.node_tree.nodes.new('ShaderNodeTexImage')
texImage.image = bpy.data.images.load("D:\\Cool Projects\\Paperspace\\3-D Models\\Background.jpg")
mat.node_tree.links.new(bsdf.inputs['Base Color'], texImage.outputs['Color'])

ob = context.view_layer.objects.active
```

### 将其分配给对象

选择必须应用以下纹理的对象，并将其设置为包含所有节点和链接的声明变量。最后一步是将我们的维度查看空间从默认的实体视口着色更改为渲染视口着色。我们可以注意到，选定的对象已经获得了我们最初选择的所需纹理图像。这个完整的步骤可以由下面显示的代码块来执行。

```py
# Assign it to object
if ob.data.materials:
    ob.data.materials[0] = mat
else:
    ob.data.materials.append(mat)

# Change the ViewPort Shading to RENDERED    
for area in bpy.context.screen.areas: 
    if area.type == 'VIEW_3D':
        for space in area.spaces: 
            if space.type == 'VIEW_3D':
                space.shading.type = 'RENDERED'
```

### 保存渲染图像

最后一步是将纹理网格保存到用户选择的所需路径位置。这个步骤类似于前面讨论的图像渲染技术。确保您设置了所需的路径，并相应地按照前面的方法进行操作，或者查看下面显示的代码块，以将渲染的图像保存在所需的位置。一旦这一步完成，我们可以相应地结合背景和纹理。

```py
### Rendering Procedure
render = bpy.context.scene.render
scale = render.resolution_percentage / 100

FILE_NAME = "Textured Monkey.png"
FILE_PATH = "D:\\Cool Projects\\Paperspace\\3-D Models\\Textured Monkey.png"

# Save Previous Path
previous_path = bpy.context.scene.render.filepath

# Render Image
bpy.context.scene.render.filepath = FILE_PATH
bpy.ops.render.render(write_still=True)

# Restore Previous Path
bpy.context.scene.render.filepath = previous_path
```

---

## 背景和纹理的最终组合

![](img/23e4fe5576bb04059b8ca142df7d349b.png)

如果到目前为止你已经成功地完成了教程，我们已经实现了添加背景和添加期望的纹理到我们的网格对象的任务。虽然我们已经单独完成了这两项任务，但是当我们使用我们获得的知识将这两个元素结合在一起并将其包装成一个实体时，它会变得更好。上面的图像是当你尝试对物体进行背景和纹理的组合时，你将会得到的最终结果。

为了在网格上执行背景和纹理的组合，您可以遵循本文的 Blender only 实现，或者遵循教程的 Python 编码实现，或者使用从这两个单独方面获得的知识的混合，从而产生可能的最佳结果。Blender 文件和 Python 文件都将被提供。如果用户被困在某个特定的点上，他们可以自由地访问这些实用程序来消除他们的困惑。如果您确实遇到了任何问题，请调试它们，因为这将帮助您了解更多信息。

---

## 结论

![](img/0cd9fff0e98af85a46f9b55f06c6790f.png)

Photo by [Micheile Henderson](https://unsplash.com/@micheile?utm_source=ghost&utm_medium=referral&utm_campaign=api-credit) / [Unsplash](https://unsplash.com/?utm_source=ghost&utm_medium=referral&utm_campaign=api-credit)

在本文中，我们学习了如何在 Blender 中添加背景和纹理。对于这两个任务，我们知道如何在 Blender 中用它提供给开发者的众多工具来实现它们。除了使用 Blender 提供的开发工具之外，我们还了解了如何在众多不同 Blender 布局之一提供的文本编辑器中借助 Python 脚本来实现和执行添加相应背景和纹理的任务的完整过程。一旦我们单独实现了这些元素，我们最终会将它们结合起来，创建一个改进的、更美观的渲染图像。

在这个 3d 建模系列的第一部分中，我们了解了如何实现多个猴子网格并在多摄像机视图中查看它们。虽然我们在第一节中介绍了大部分基本概念，但我们在本文中的主要焦点是更深入地探讨 Blender 的视觉方面。我们添加了背景和纹理，以提供更好的外观，使其更具美感。在这个三维建模系列的下一部分，我们将分别研究如何执行动画和如何使用 SMPL 模型。在那之前，继续尝试，享受学习吧！


考虑采用不同的方法：如果您在使特定例程正常工作方面遇到困难，您可能希望放弃这个想法，尝试完全不同的方法。在大多数情况下，Excel 提供了几种实现相同目标的替代方法。

使用调试工具栏

## 结论

调试和错误处理是 VBA 开发人员必备的技能。通过有效地管理错误和调试我们的代码，我们可以创建更健壮和无错误的宏。应用最佳实践，如适当的代码格式化、注释和使用可用的调试工具，将帮助我们高效地预防和解决错误。

## 练习

1. 打开一个新的 Excel 工作簿并导航到 Visual Basic 编辑器（VBE）。
2. 在 VBE 中，插入一个新模块来编写 VBA 代码。
3. 创建一个名为`CalculateStatistics`的子例程，不带任何参数。
4. 声明用于存储输入值和计算统计数据的必要变量。
5. 使用高级错误处理技术（如`On Error GoTo`、`On Error Resume Next`和`Err.Raise`）实现错误处理。
6. 提示用户使用`Application.InputBox`方法从工作表输入一系列数字。
7. 使用`WorksheetFunction`对象在所选范围上执行以下计算：
   - 计算数字的总和。
   - 计算数字的平均值。
   - 计算范围内的最大值。
   - 计算范围内的最小值。
8. 在单独的消息框中显示计算出的统计数据。
9. 包括全面的错误处理，以处理诸如无效输入、空选择、范围内的非数字值或除零错误等情况。
10. 通过使用不同的输入执行宏来测试它，并验证它有效地处理错误并提供准确的结果。

## 加入我们书籍的 Discord 空间

加入书籍的 Discord Workspace，获取最新更新、优惠、全球技术动态、新发布和与作者的会话：

**[`discord.bpbonline.com`](https://discord.bpbonline.com)**

![](img/ms-adv-xcl-fm1.png)

# 第二十二章 VBS 中的用户表单和用户输入

## 介绍

用户表单和用户输入是在 Visual Basic Scripting（VBS）中创建交互式和用户友好应用程序的重要方面。用户表单允许开发人员设计直观的界面，并捕获用户输入以实现各种目的。通过利用诸如标签、文本框、按钮等控件，VBS 开发人员可以创建动态、响应迅速的表单，从而增强整体用户体验。

在本章中，我们将探讨在 VBS 中创建用户表单的过程，包括设计表单布局、添加控件和处理事件。我们还将讨论如何将用户输入整合到您的脚本中，使您的应用程序能够响应用户操作并执行相关任务。

## 结构

在本章中，我们将介绍以下主题：

+ 用户表单
+ 创建用户表单
+ 添加其他控件
+ 处理控件的事件

## 目标

本章结束时，读者将了解用户表单以及如何创建它们，添加其他控件以及处理控件的事件。了解 VBS 中的用户表单和用户输入将使您能够构建满足用户特定需求的交互式和功能性应用程序。

## 用户表单

用户表单用于创建自定义对话框。参考以下图 22.1：

![图 22.1](img/ms-adv-xcl-Figure_22.1.png)

图 22.1：用户表单

## 创建用户表单

要创建用户表单，请按照以下步骤操作：

1. 点击插入菜单
2. 选择 UserForm，如图 22.2（a）所示。
3. 这将在您的工作簿中添加一个对象 UserForm1，如图 22.2（b）所示。
4. 使用属性窗口更改表单的名称、行为和外观。例如，要更改表单上的标题，设置`Caption`属性，如图 22.2（c）所示

参考图 22.2：

![图 22.2](img/ms-adv-xcl-Figure_22.2.png)

图 22.2：创建用户表单

## 添加其他控件

要添加其他控件，请按照以下步骤操作：

1. 点击工具栏中的工具箱，如图 22.3（a）所示。
2. 将控件拖放到表单上，如图 22.3（b）所示。
3. 从属性窗口更改属性，如名称、字体等，如图 22.3（c）所示

参考图 22.3：

![图 22.3](img/ms-adv-xcl-Figure_22.3.png)

图 22.3：添加其他控件

## 处理控件的事件

要处理控件的事件，请按照以下步骤操作：

1. 打开表单的代码窗口。
2. 选择表单控件。
3. 从项目资源管理器窗口中点击查看代码工具，如图 22.4（a）所示。
4. 从图 22.4（b）中选择您在表单中放置的控件。
5. 选择您控件的事件，如图 22.4（c）所示。
6. 按照图 22.4（d）中所示编写事件代码。

![](img/ms-adv-xcl-Figure_22.4.png)

图 22.4：处理控件事件

## 场景 30

创建一个用户表单，用于接受参与者的信息以报名培训。该表单应包含“插入”和“取消”命令按钮。单击“插入”按钮时，表单中输入的信息必须进入 Excel。单击“取消”按钮时，表单应关闭。

### 解决方案

按照给定的步骤：

1. 插入一个用户表单。
2. 从属性窗口更改名称和标题。
3. 表单的名称应为`USR_enrol`。
4. 标题应为培训报名表。
5. 设计如图 22.5 所示的表单：

![](img/ms-adv-xcl-Figure_22.5.png)

图 22.5：场景 30 解决方案

在这里，

+ 标签：显示描述性文本。
+ 文本框：文本框是用户输入信息最常用的控件。
+ ListBox：显示值列表并允许选择一个或多个。
+ ComboBox：结合了 ListBox 和 TextBox 的功能。用户可以像使用 TextBox 一样输入新值，或者像使用 ListBox 一样选择现有值。
+ 框架：创建一个功能性和视觉控制组。
+ 属性：属性（特性或变量）。
+ 方法：对象将执行的操作与属性。

参考以下表 22.1：

| 控件 | 名称 | 属性 | 值 |
| --- | --- | --- | --- |
| 标签 | LBL_标题 | 标题 | Ritu Arora 学院。 |
| 标签 | LBL_name | 标题 | 姓名 |
| 标签 | LBL_address | 标题 | 地址 |
| 标签 | LBL_contactno | 标题 | 联系电话 |
| 标签 | LBL_电子邮件 | 标题 | 电子邮件地址 |
| 标签 | LBL_主题 | 标题 | 主题 |
| 文本框 | TXT_name |  |  |
| 文本框 | TXT_address |  |  |
| 文本框 | TXT_contactno |  |  |
| 文本框 | TXT_email |  |  |
| 文本框 | TXT_companyname | 文本 | 输入您的公司名称 |
| 框架 | FRM_详细信息 | 标题 | 其他详细信息 |
| 组合框 | CBO_subject | 标题 |  |
| 选项按钮 | OPT_company | 标题 | 公司 |
| 选项按钮 | OPT_Personal | 标题 | 个人 |
| 命令按钮 | CMD_insert | 标题 | 插入 |
| 命令按钮 | CMD_cancel | 标题 | 取消 |

表 22.1：员工用户表单

## 结论

总之，用户表单和用户输入是 Visual Basic Scripting（VBS）的基本组成部分，允许开发人员创建交互式和用户友好的应用程序。通过利用用户表单，开发人员可以设计直观的界面，捕获用户输入，并增强整体用户体验。整合用户表单并有效管理用户输入可以极大地提高 VBS 应用程序的功能性和可用性。

## 练习

1. 创建一个名为`RegistrationForm`的用户表单，用于捕获活动注册的用户信息。该表单应包括以下控件：
   - 标签：“姓名：”，“电子邮件：”，“电话：”，“活动：”，“付款方式：”
   - 文本框：用户输入他们的姓名、电子邮件和电话号码。
   - 组合框：包含用户可选择的事件列表。
   - 选项按钮：用户选择他们偏好的付款方式（例如，“信用卡”，“PayPal”，“现金”）。
   - 命令按钮：“提交”和“清除”。

你的任务是设计具有适当控件的用户表单，设置它们的属性，并处理提交和清除按钮的事件。

## 加入我们书籍的 Discord 空间

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新发布和与作者的交流：

**[`discord.bpbonline.com`](https://discord.bpbonline.com)**

![](img/ms-adv-xcl-fm1.png)

# 第二十三章 高级 VBA 技术和最佳实践

## 介绍

在本章中，我们深入探讨了高级 VBA 技术和最佳实践，以增强 Excel 应用程序的功能和效率。我们探讨了初始化控件值、使用选项按钮、创建自定义按钮和用户表单、利用 Add-ins、实现大小写转换 Add-In 以及通过代码创建菜单等主题。通过掌握这些高级技术，读者将更深入地了解 VBA 编程，并能够构建更强大和用户友好的 Excel 应用程序。

## 结构

在本章中，我们将讨论以下主题：

+ 给控件初始值的代码
+ 选项按钮的代码
+ 插入按钮的代码
+ 显示用户表单的代码
+ Add-ins
+ 更改大小写表单的代码
+ 通过代码创建菜单

## 目标

通过本章结束，读者将学习到关于高级 VBA 技术和最佳实践以增强其 Excel 应用程序的知识。

## 给控件初始值的代码

要给控件初始值，按照以下步骤进行：

1. 从项目资源管理器中选择查看代码表单。
2. 选择 UserForm 对象。
3. 选择初始化事件。

参考以下图 23.1：

![](img/ms-adv-xcl-Figure_23.1.png)

图 23.1：给控件初始值

代码如下：

```
Private Sub UserForm_Initialize()
TXT_name.Value = ""
TXT_address.Value = ""
TXT_contact_no.Value = ""
TXT_company_name.Value = ""
CBO_subject.AddItem "MS Excel"
CBO_subject.AddItem "VBA with Excel"
CBO_subject.AddItem "MS Word"
CBO_subject.AddItem "MS Powerpoint"
CBO_subject.AddItem "MS Office"
CBO_subject.AddItem "MS Access"
CBO_subject.AddItem "MS Project"
OPT_company.Value = True
End Sub
```

## 选项按钮的代码

要应用选项按钮，请按照以下步骤进行：

1. 双击`OPT_company`

```
Private Sub OPT_company_Click()
'当用户选择此选项时，txt_companyname 文本框将可见。
TXT_companyname.Visible = True
End Sub
```

2. 双击`OPT_personal`

```
Private Sub OPT_personal_Click()
'当用户选择此选项时，txt_companyname 文本框将不可见
TXT_companyname.Visible = False
End Sub
```

参考以下图 23.2：

![](img/ms-adv-xcl-Figure_23.2.png)

图 23.2：添加选项按钮

## 插入按钮的代码

参考以下图 23.3：

![](img/ms-adv-xcl-Figure_23.3.png)

图 23.3：添加插入按钮

双击插入按钮

```
Private Sub CMD_insert_Click()
' 代码查找下一个空单元格
ActiveWorkbook.Sheets("Training Enrollment").Activate
Range("a1").Select
Do
If IsEmpty(ActiveCell) = False Then
ActiveCell.Offset(1, 0).Select
End If
Loop Until IsEmpty(ActiveCell) = True
' 代码将表单中的值放入 Excel
ActiveCell.Value = TXT_name.Value
ActiveCell.Offset(0, 1).Value = TXT_address.Value
ActiveCell.Offset(0, 2).Value = TXT_contactno.Value
ActiveCell.Offset(0, 3).Value = TXT_email.Value
ActiveCell.Offset(0, 4).Value = CBO_subject.Value
If OPT_personal.Value = True Then
ActiveCell.Offset(0, 5).Value = "个人"
Else
ActiveCell.Offset(0, 5).Value = TXT_companyname.Value
End If
TXT_name.Value = ""
TXT_address.Value = ""
TXT_contact_no.Value = ""
TXT_email.Value = ""
TXT_companyname.Value = "输入您的公司名称"
TXT_companyname.Visible = False
CBO_subject.Value = ""
OPT_company.Value = True
End Sub
```

在插入值后清除表单，请按照以下步骤操作：

1. 双击取消按钮。
2. 然后编写以下代码：

```
Private Sub CMD_cancel_Click()
Unload Me
End Sub
```

## 显示用户表单的代码

要从 Excel 运行用户表单，插入一个模块并编写一个宏：

```
Sub Enrol_form()
USR_enrol.Show
End Sub
```

## 插件

插件是单独的实用程序。它们为软件提供一些额外的功能。插件的扩展名是`.XLAM`。在 Excel 中，我们有一些现成的插件，如求解器、分析工具包、条件求和向导等。

## 场景 31

创建一个插件，根据用户选择的选项将大小写转换为大写/小写/首字母大写。

### 解决方案

按照给定的步骤操作：

1. 设计一个插件表单，如图 23.4 所示：

![](img/ms-adv-xcl-Figure_23.4.png)

图 23.4：设计插件表单

2. 打开一个新的 Excel 工作簿。
3. 打开 Visual Basic 编辑器。
4. 插入一个用户表单，并将其命名为`Changecase`。
5. 给标题改变大小写。
6. 在表单上拖动对象。
7. 设计如下所示的表 23.1：

| 对象 | 名称 | 属性 | 值 |
| --- | --- | --- | --- |
| 引用编辑 | Refselect |  |  |
| 选项按钮 | Optupper | 标题 | 大写 |
| 选项按钮 | Optlower | 标题 | 小写 |
| 选项按钮 | Optproper | 标题 | 首字母大写 |
| 命令按钮 | Cmdexit | 标题 | 退出 |

表 23.1：选项按钮

8. 打开`Changecase`表单的代码窗口
9. 为不同的控件编写代码

## 更改大小写表单的代码

双击`OPTupper`控件。

```
Private Sub OPTupper_Click()
'当用户选择此选项时，将转换为大写
Dim rng As Range, wscell As Range
Set rng = Range(refselect)
For Each wscell In rng
wscell.Value = UCase(wscell.Value)
Next
End Sub
```

参考以下图 23.5：

![](img/ms-adv-xcl-Figure_23.5.png)

图 23.5：小写

现在，双击`OPTlower`控件。

```
Private Sub optlower_Click()
'当用户选择此选项时，将转换为大写
Dim rng As Range, wscell As Range
Set rng = Range(refselect)
For Each wscell In rng
wscell.Value = LCase(wscell.Value)
Next
End Sub
```

参考以下图 23.6：

![](img/ms-adv-xcl-Figure_23.6.png)

图 23.6：ProperCase

双击`opt_upper`控件并编写以下代码

```
Private Sub optproper_Click()
'当用户选择此选项时，将转换为大写
Dim rng As Range, wscell As Range
Set rng = Range(refselect)
For Each wscell In rng
wscell.Value = Application.WorksheetFunction.Proper(wscell.Value)
Next
End Sub
```

双击`cmdexit`控件

```
Private Sub cmdExit_Click()
End
End Sub
```

插入一个模块并编写一个宏来显示`Changecase`表单

```
Sub show()
Changecase.show
End Sub
```

## 通过代码创建菜单

参考以下代码：

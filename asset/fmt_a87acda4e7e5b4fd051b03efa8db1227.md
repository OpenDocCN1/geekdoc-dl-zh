
Unicode 的最初目标是定义所有其他字符集（ASCII、Latin 1 等）的超集，以表示世界上所有的语言。Unicode 联盟制作了欧洲、亚洲、非洲和近东语言的大多数字母和文字的字符表，并为字符分配了数值。Unicode 从一个 16 位代码开始，最多可以表示 65,000 个字符。该代码随后扩展到 32 位，值范围从十六进制的 `0` 到 `10FFFF`。因此，Unicode 代码空间占据了 32 位中的 24 位，对应 1,114,112 个有效字符的容量。

标准化的 Unicode 字符集称为通用字符集（UCS）。它分为几个平面，其中基本多语言平面（BMP）包含所有常用字符，但一些中文表意文字除外。BMP 中的字符适合 2 字节代码（UCS-2）。正如我们所见，4 字节代码（UCS-4）可以表示超过一百万个字符。它涵盖了所有 UCS-2 字符和稀有字符：历史文字、一些数学符号、私有字符等。

Unicode 通过码位和名称来标识每个字符或符号。码位由 `U+` 前缀和一个十六进制数字组成，从 `U+0000` 开始，例如：

```
U+0041 LATIN CAPITAL LETTER A
U+0042 LATIN CAPITAL LETTER B
U+0043 LATIN CAPITAL LETTER C
...
U+0391 GREEK CAPITAL LETTER ALPHA
U+0392 GREEK CAPITAL LETTER BETA
U+0393 GREEK CAPITAL LETTER GAMMA
```

我们分别使用 `ord()` 和 `chr()` 函数获取字符的码位和码位对应的字符：

```python
ord('C'), ord('G')    # (67, 915)
hex(67), hex(915)     # ('0x43', '0x393')
chr(67), chr(915)     # ('C', 'G')
```

Unicode 将相同文字的字符分组在连续的代码块中。它们从字母文字开始：拉丁文、希腊文、西里尔文、希伯来文、阿拉伯文、印度文等，然后是符号区域，以及亚洲表意文字或字母。中文、日文和韩文（CJK）使用的表意文字被统一以避免重复。表 4.5 显示了文字分配。分配给亚洲文字的空间占据了表格的大部分。

**表 4.5**

通用字符集的 Unicode 子范围分配（简化）

| 代码 | 名称 | 代码 | 名称 |
| --- | --- | --- | --- |
| 0000 | 基本拉丁文 | 1400 | 统一加拿大原住民音节文字 |
| 0080 | Latin-1 补充 | 1680 | 欧甘文 |
| 0100 | 拉丁文扩展-A | 16A0 | 卢恩字母 |
| 0180 | 拉丁文扩展-B | 1780 | 高棉文 |
| 0250 | IPA 扩展 | 1800 | 蒙古文 |
| 02B0 | 间隔修饰字母 | 1E00 | 拉丁文扩展附加 |
| 0300 | 组合变音符号 | 1F00 | 希腊文扩展 |
| 0370 | 希腊文和科普特文 | 2000 | 通用标点 |
| 0400 | 西里尔文 | 2800 | 盲文图案 |
| 0500 | 西里尔文补充 | 2E80 | CJK 部首补充 |
| 0530 | 亚美尼亚文 | 2F00 | 康熙部首 |
| 0590 | 希伯来文 | 3000 | CJK 符号和标点 |
| 0600 | 阿拉伯文 | 3040 | 平假名 |
| 0700 | 叙利亚文 | 30A0 | 片假名 |
| 0750 | 阿拉伯文补充 | 3100 | 注音符号 |
| 0780 | 塔纳文 | 3130 | 韩文兼容字母 |
| 07C0 | NKo 文 | 3190 | 汉文训读 |
| 0800 | 撒马利亚文 | 31A0 | 注音符号扩展 |
| 0900 | 天城文 | 3200 | 带圈 CJK 字母和月份 |
| 0980 | 孟加拉文 | 3300 | CJK 兼容 |
| 0A00 | 古尔穆基文 | 3400 | CJK 统一表意文字扩展 A |
| 0A80 | 古吉拉特文 | 4E00 | CJK 统一表意文字 |
| 0B00 | 奥里亚文 | A000 | 彝文音节 |
| 0B80 | 泰米尔文 | A490 | 彝文部首 |
| 0C00 | 泰卢固文 | AC00 | 韩语音节 |
| 0C80 | 卡纳达文 | D800 | 高位替代区 |
| 0D00 | 马拉雅拉姆文 | E000 | 私用区 |
| 0D80 | 僧伽罗文 | F900 | CJK 兼容表意文字 |
| 0E00 | 泰文 | 10000 | 线形文字 B 音节文字 |
| 0E80 | 老挝文 | 10140 | 古希腊数字 |
| 0F00 | 藏文 | 10190 | 古代符号 |
| 1000 | 缅甸文 | 10300 | 古意大利文 |
| 10A0 | 格鲁吉亚文 | 10900 | 腓尼基文 |
| 1100 | 韩文字母 | 10920 | 吕底亚文 |
| 1200 | 埃塞俄比亚文 | 12000 | 楔形文字 |
| 13A0 | 切罗基文 | 100000 | 补充私用区-B |

### 4.1.3 字符组合与规范化

Unicode 允许从一个基本字符和一个或多个变音符号组合成重音字符。法语 *Ê* 或斯堪的纳维亚语 *Å* 就是这种情况。这两个字符都有一个单独的码位：

```
U+00CA LATIN CAPITAL LETTER E WITH CIRCUMFLEX
U+00C5 LATIN CAPITAL LETTER A WITH RING ABOVE
```

它们也可以被定义为两个按键的序列：`E + ˆ` 和 `A + ˚`，分别对应于

`U+0045 LATIN CAPITAL LETTER E` `U+0302 COMBINING CIRCUMFLEX ACCENT`

和

`U+0041 LATIN CAPITAL LETTER A` `U+030A COMBINING RING ABOVE`

由此产生的图形符号被称为字形。字形是一个“自然”的字符或符号。它可能对应于单个码位，如 `E` 或 `A`，也可能由组合产生，如 `Ê` 或 `Å`。

这可能会使两个字符的比较变得困难：我们看到 `E + ˆ` 和 `Ê` 具有相同的渲染效果，但我们如何从它们的 Unicode 编码来确定它们是相等的呢？从视觉上看，这两个字母是相同的：

```python
e_1 = '\N{LATIN CAPITAL LETTER E WITH CIRCUMFLEX}'  # 'Ê'
e_2 = '\N{LATIN CAPITAL LETTER E}\N{COMBINING CIRCUMFLEX ACCENT}'  # 'Ê'
```

但码位是不同的：

```python
e_1 == e_2  # False
```

因为我们有：

```python
[hex(ord(cp)) for cp in e_1]  # ['0xca']
[hex(ord(cp)) for cp in e_2]  # ['0x45', '0x302']
```

为了解决这个问题，Unicode 标准定义了规范化过程，将一个字符分解为规范的码位序列，然后再将其重新组合。这被称为规范化形式分解（NFD）和组合（NFC）。例如，`Ê` 将被分解为 `U+0045` + `U+0302`，因此等于 `E` 和 `ˆ`。我们使用 `unicodedata.normalize(form, unistr)` 函数来执行此操作。作为 `form`，我们使用 `'NFD'` 将字符串分解为规范序列：

```python
[hex(ord(cp)) for cp in unicodedata.normalize('NFD', e_1)]  # ['0x45', '0x302']
[hex(ord(cp)) for cp in unicodedata.normalize('NFD', e_2)]  # ['0x45', '0x302']
```

使用 `'NFC'` 则进行分解并重新组合：

```python
[hex(ord(cp)) for cp in unicodedata.normalize('NFC', e_2)]  # ['0xca']
```

这也将使两个外观相似的字符等效，例如长度单位埃格斯特朗，用码位 `U+212B` 表示的 `Å`，与瑞典语字母 `Å` 等效。由于分解总是遵循相同的固定顺序，我们将能够比较字符串。

```python
unicodedata.normalize('NFC', e_1) == unicodedata.normalize('NFC', e_2)  # True
```

除了 NFD 和 NFC，Unicode 还增加了兼容性概念，即兼容性分解（NFKD）和组合（NFKC）。`fi` 连字（`U+FB01`）就是一个例子，NFKD 将其分解为 `U+0066` + `U+0069`，使其等同于两个字母的序列：`f i`。我们可以使用相同的 `normalize()` 函数，这次使用 `'NFKC'` 和 `'NFKD'`。

### 4.1.4 Unicode 字符属性

Unicode 为每个码位关联了一系列属性。此列表在 Unicode 字符数据库中定义，包括码位的名称（字符名称）、其所谓的通用类别——它是字母、数字、标点符号、符号、标记还是其他——其文字名称（例如拉丁文或阿拉伯文）以及其码位区块（The Unicode Consortium 2012）。

每个属性都有一组可能的值。表 4.6 显示了通用类别的这组值，其中每个值由一个或两个字母组成。第一个字母是主类，第二个是其子类。例如，`L` 对应于字母，`Lu` 对应于大写字母；`Ll` 对应于小写字母，而 `N` 对应于数字，`Nd` 对应于十进制数字。

**表 4.6**

通用类别的值及其简称和全称。*左列*列出了主类，*右列*列出了子类。根据 The Unicode Consortium (2012)

| 主类 | 子类 |
| --- | --- |
| 简称 | 全称 | 简称 | 全称 |
| --- | --- | --- | --- |
| L | Letter |   |   |
|   |   | Lu | Uppercase_Letter |
|   |   | Ll | Lowercase_Letter |
|   |   | Lt | Titlecase_Letter |
|   |   | Lm | Modifier_Letter |
|   |   | Lo | Other_Letter |
| M | Mark |   |   |
|   |   | Mn | Nonspacing_Mark |
|   |   | Mc | Spacing_Mark |
|   |   | Me | Enclosing_Mark |
| N | Number |   |   |
|   |   | Nd | Decimal_Number |
|   |   | Nl | Letter_Number |
|   |   | No | Other_Number |
| P | Punctuation |   |   |
|   |   | Pc | Connector_Punctuation |
|   |   | Pd | Dash_Punctuation |
|   |   | Ps | Open_Punctuation |
|   |   | Pe | Close_Punctuation |
|   |   | Pi | Initial_Punctuation |
|   |   | Pf | Final_Punctuation |
|   |   | Po | Other_Punctuation |
| S | Symbol |   |   |
|   |   | Sm | Math_Symbol |
|   |   | Sc | Currency_Symbol |
|   |   | Sk | Modifier_Symbol |
|   |   | So | Other_Symbol |
| Z | Separator |   |   |
|   |   | Zs | Space_Separator |
|   |   | Zl | Line_Separator |
|   |   | Zp | Paragraph_Separator |
| C | Control |   |   |
|   |   | Cc | Control |
|   |   | Cf | Format |
|   |   | Cs | Surrogate |
|   |   | Co | Private_Use |
|   |   | Cn | Unassigned |

在 Python 中，我们使用以下方式提取字符名称和类别：

```python
unicodedata.name('G')  # 'GREEK CAPITAL LETTER GAMMA'
unicodedata.category('G')  # 'Lu'
```

我们可以在 Python 正则表达式中使用这些 Unicode 属性，通过它们的名称来搜索字符、类别、区块和文字。然而，我们需要导入 `regex` 模块，而不是标准的 `re`。我们使用 `\N{name}` 构造来匹配特定的码位，其中 `name` 是码位的名称，或者使用其十六进制 `\uxxxx` 代码（参见表 2.1），例如：

*   `\N{LATIN CAPITAL LETTER E WITH CIRCUMFLEX}` 和 `\u00CA` 匹配 `Ê`，以及

*   `\N{GREEK CAPITAL LETTER GAMMA}` 和 `\u0393` 匹配 `Γ`。

我们使用第 3.3.5 节介绍的 `\p{property}` 构造来匹配区块、类别和文字中的码位，或者使用其补集 `\P{property}` 来匹配不具有该属性的码位：

**对于区块**，

我们通过将 `property` 替换为表 4.5 中的区块名称来构建 Python 正则表达式。Python 还要求一个 `In` 前缀，并且空格需要替换为下划线，如 `InBasic_Latin` 或 `InLatin_Extended-A`。

例如，`\p{InGreek_and_Coptic}` 匹配希腊文和科普特文区块中的码位，其 Unicode 范围是 `[0370..03FF]`。这大致对应于希腊字符。但是，该区块中的一些码位未分配，另一些是科普特字符。

**对于通用类别**，

我们使用表 4.6 中的长名或短名，分别为 `Letter` 或 `Lu`。例如，`\p{Currency_Symbol}` 匹配货币符号，`\P{L}` 匹配所有非字母字符。

**对于文字**，

我们使用表 4.7 中的名称。该正则表达式将匹配属于该文字的所有码位，即使它们分散在不同的区块中。例如，正则表达式 `\p{Greek}` 匹配希腊文和科普特文、希腊文扩展和古希腊数字区块中的希腊字符，分别为 `[0370..03FF]`、`[1F00..1FFF]` 和 `[10140..1018F]`，忽略这些区块中未分配的码位以及可能属于其他文字（此处为科普特文）的字符。

**表 4.7**

Unicode 文字名称

| Arabic Armenian Avestan Balinese Bamum Bengali Bopomofo Braille Buginese Buhid |
| --- |
| Canadian_Aboriginal Carian Cham Cherokee Common Coptic Cuneiform Cypriot Cyrillic |
| Deseret Devanagari Egyptian_Hieroglyphs Ethiopic Georgian Glagolitic Gothic Greek |
| Gujarati Gurmukhi Han Hangul Hanunoo Hebrew Hiragana Imperial_Aramaic Inherited |
| Inscriptional_Pahlavi Inscriptional_Parthian Javanese Kaithi Kannada Katakana Kayah_Li |
| Kharoshthi Khmer Lao Latin Lepcha Limbu Linear_B Lisu Lycian Lydian Malayalam |
| Meetei_Mayek Mongolian Myanmar New_Tai_Lue Nko Ogham Ol_Chiki Old_Italic |
| Old_Persian Old_South_Arabian Old_Turkic Oriya Osmanya Phags_Pa Phoenician Rejang |
| Runic Samaritan Saurashtra Shavian Sinhala Sundanese Syloti_Nagri Syriac Tagalog |
| Tagbanwa Tai_Le Tai_Tham Tai_Viet Tamil Telugu Thaana Thai Tibetan Tifinagh Ugaritic |
| Vai Yi |

实际上，以下三条指令分别匹配由 ASCII 字符、希腊字母和科普特字母区块中的字符以及希腊字母组成的行：

```python
import regex as re
alphabet = 'abgdezhjiklμnxoprstufqyw'
match = re.search(r'^\p{InBasic_Latin}+$', alphabet)
match     # None
match = re.search(r'^\p{InGreek_and_Coptic}+$', alphabet)
match     # matches alphabet
match = re.search(r'^\p{Greek}+$', alphabet)
match     # matches alphabet
```

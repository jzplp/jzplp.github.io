# 大模型词表的介绍和构建（未完成）
每个大模型都包含一个词表，其中有token和对应文案的映射关系。这里我们以Qwen3模型为例，介绍大模型词表文件，介绍词表的构建方式，推理时分词过程等。
todo 完善一下引子

## 字符集和编码方式
介绍大模型的词表与分词之前，需要了解字符的编码方式。这里描述了下文中会提到的几种字符集和编码方式。

### ASCII
ASCII的全称为American Standard Code for Information Interchange，翻译为中文是美国信息交换标准代码，在1967年首次推出，是世界范围内使用非常广泛的编码，后续很多字符编码都会兼容它。ASCII一共定义了128个字符，全部字符表如下图：

​![](/2026/vocab-1.png)

观察字符表，可以看到0-32以及127字符是控制字符和通信字符和空格等。33-126的字符都是可展示字符，例如数字，大小写字母，英文标点符号等等。ASCII占用7位二进制位，正好一个放在一个字节（8位）中，且首个二进制位为0，样它的字节值和编号是一致的，即取值范围为0-127。例如：

```
字符 0
ASCII编号 48
十六进制 30
二进制 00110000

字符 a
ASCII编号 97
十六进制 61
二进制 01100001
```

### Latin-1
Latin-1编码也叫做ISO-8859-1编码，其中Latin是拉丁字母的意思。Latin-1编码是在ASCII的基础上进行了扩展，从128个字符扩展到了256个字符，正好是8位一个字节。全部字符表如下图。注意图片实际上是以16进制的二维表格形式表示的，其中左边表头表示前四位即第一个16进制数，上面表头表示后四位即第二个二进制数。例如字符0的16进制字节值为30，因此左表头选3，上表头选0。

​![](/2026/vocab-2.png)

可以看到，Latin-1编码的前128个字符，即字节值为0-127的字符，和ASCII编码是一模一样的，因此Latin-1保留了对ASCII的兼容性。从第129个值，即0x80，也是8位的第一个字节是1时，就是Latin-1独立的编码值。

Latin-1的后128个字符值中，0x80-0xA0这33个，以及0xAD共34个是控制字符或不可展示字符。其余值为可展示字符，一般为西欧国家使用的字母，以及一些货币等符号。Latin-1的使用程度远不如ASCII广泛。

最后再总结一下Latin-1编码全部256个字符中，可展示字符的数量和位置，一共188个字符：

* 0x21 - 0x7E 十进制33-126 共94个
* 0xA1 - 0xAC 十进制161-172 共12个
* 0xAE - 0xFF 十进制174-255 共82个

### Unicode字符集
ASCII和Latin-1等编码只有几百个字符，世界有至少几百种语言，这么一点字符数量是远远无法表示的。因此为了表示世界上大部分语言符号，例如中文/韩语等，需要一些更大的字符集。Unicode就是来解决这个问题的。

Unicode中文名统一码，是由统一码联盟推出的字符集标准，收录了十几万个字符。它给世界上大部分语言的字符都设置了一个独一无二的序号，方便世界各地人们使用设备交流，同时emoji这种表情符号，被收录到了Unicode中。

Unicode字符序号的范围是0x000000-0x10FFFF，一共可以包含1114112个字符，但目前还没有分配完毕。其中部分已经分配的区域举例如下：

| 完整16进制范围 | U+表示 | 字符含义 |
| - | - | - |
| 0x000000-0x0000FF | U+0000–U+00FF | 与Latin-1相同 |
| 0x000100-0x00024F | U+0100–U+024F | 拉丁文扩展字符 |
| 0x000400-0x0004FF | U+0400–U+04FF | 西里尔字母 |
| 0x004E00-0x009FFF | U+4E00-U+9FFF | CJK统一表意符号（大部分中文字符） |

其中U+表示是Unicode字符值（又叫做Unicode码点）的表示形式。其中U+后面至少有4个16进制数字，不足往前补0。因此前面提到Unicode字符序号的完整范围范围也可以被表示为U+0000-U+10FFFF。在表中也能看到，Unicode字符集的前256个序号，是和Latin-1相同的，这也是考虑到兼容性故意设置的。

不过要注意的是，Unicode是字符集而不是编码方式。字符集指的是“对每个字符编号”，每个字符有独一无二的号码。而编码方式指的是“拿到字符编号之后，让这些字符如何在设备中存储”。

对于前面的ASCII和Latin-1字符集，由于只需要一个字节就能完整存储，不需要额外考虑存储方式，因此这两个字符集和编码方式可以看作是一体的。但是Unicode里面包含十几万个字符，一两个字节是无法完整表示的，这时候讨论存储方案就有了意义。例如可以定长存储，即使用4个字节32位完整的表示每一个值；或者不定长存储，即值较小的字符用少量字节，值较大的字符用较多字节。UTF-8，UTF-16和UTF-32都是Unicode字符集中不同的编码方式。

### UTF-32
UTF-32的全称为Unicode Transformation Format 32-bit，即是用32bit表示Unicode字符的编码方式。它是最简单的定长编码方式，将所有的字符都以32个二进制位，即4个字节表示即可。当然所有Unicode字符都用不满32位的，因此会在左侧补0。例如下面的表格：

| 字符 | Unicode码点 | Unicode码点二进制 | UTF-32十六进制 | UTF-32二进制 |
| :-: | - | - | - | - |
| a | U+0061 | 01100001 | 0x00000061 | 00000000 00000000 00000000 01100001 |
| ù | U+00F9 | 11111001 | 0x000000F9 | 00000000 00000000 00000000 11111001 |
| 我 | U+6211 | 01100010 00010001 | 0x00006211 | 00000000 00000000 01100010 00010001 |
| 🐱 | U+1F431 | 1 11110100 00110001 | 0x0001F431 | 00000000 00000001 11110100 00110001 |

上面的例子中分别列举了ASCII字符，Latin-1字符，中文字符和Emoji字符。可以看到不管哪个字符，都需要在前面补大量的0。这也很容易看出UTF-32的优劣势：优势为每个字符固定占用4字节，方便计算机处理。且存储字符串数组时方便查找，可以直接以下标*4字节的形式查找到单个字符，时间复杂度为O(1)。

劣势为占用无效空间太大。不管哪个字符前面都有无任何用处的前缀0空白。例如英文或西欧字母，只使用单个字节即可表示，但是UTF-32用4字节表示，浪费了75%的存储空间。对于中文来说，也浪费了50%的空间。

还有一个劣势为UTF-32和ASCII不兼容。虽然Unicode字符集和ASCII兼容，两者的数值都一样，但一个纯ASCII字符串，放到UTF-32中处理是会报错的。我们举个例子：

```
字符串： Ab1
对应ASCII二进制流：01000001 01100010 00110001
对应UTF-32二进制流：00000000 00000000 00000000 01000001 00000000 00000000 00000000 01100010 00000000 00000000 00000000 00110001
```

看这个例子就非常容易理解了，虽然数值一样，但是UTF-32加了前缀0，一个字符用4字节表示，因此ASCII二进制流直接被UTF-32读入时，因为里面没有前缀0，反而被理解成其它字符了。这就是不兼容的原因。

### UTF-8
前面讲到UTF-32的劣势为不兼容ASCII和无效空间太大。那么有没有编码方式可以解决这个问题呢？有的，这就是UTF-8，一种变长编码。它有1字节到4字节四种长度，形式如下：

| 字节长度 | 二进制编码形式 | 最高可表示Unicode二进制位数 |
| - | - | - |
| 1字节 | 0xxxxxxx | 7 |
| 2字节 | 110xxxxx 10xxxxxx | 11 |
| 3字节 | 1110xxxx 10xxxxxx 10xxxxxx | 16 |
| 4字节 | 11110xxx 10xxxxxx 10xxxxxx 10xxxxxx | 21 |

Unicode码点生成UTF-8编码的流程如下。下面还举了几个例子：

1. 首先将Unicode码点表示成二进制形式，但注意不要所有前缀0。
2. 根据二进制形式的位数选择UTF-8字节长度，选择一个能放的下但是字节长度最小的。
3. 将二进制形式数据填入到UTF-8编码的x中，两边都是从右往左填入。
4. 如果左侧还留着一些x没有填写，那全部补充0。

| 字符 | Unicode二进制 | 位数长度 | UTF-8二进制 |
| :-: | - | - | - |
| a | 1100001 | 7 | 0(1100001) |
| ù | 11111001 | 8 | 110(00011) 10(111001) |
| 我 | 1100010 00010001 | 15 | 1110(0110) 10(001000) 10(010001) |
| 🐱 | 1 11110100 00110001 | 17 | 11110(000) 10(011111) 10(010000) 10(110001) |

在上面例子表格的UTF-8二进制中，我用括号标记出了根据实际的二进制值填写的内容。那么为什么还有一些固定的，不可以填写实际数值内容的部分呢？那些字节前缀，实际上是用来标识编码用的。注意看每种形式的首个字节，发现除了单字节形式之外，每个前缀开始都有着和字节长度一样的1。因此我们只要看到第一个字节，就知道这个字符究竟需要花几个字节表示。再注意看每种形式的非首个字节，发现前缀都是10。这里就得到了UTF-8边长编码的几个特点，这也是为什么采用这样前缀的理由：

1. 通过首字节即可识别字符长度
2. 读取一个字节后，能够知道它是首字节还是中间字节
3. 从字节流的中间位置读取字节，最多前进/后退4个字节，就可以通过首字节前缀，定位一个字符的起始位置。

再说一下UTF-8的优势和劣势。首先劣势就是由于边长编码，存储字节数不确定，因此不能直接以O(1)的方式找到字符串下标对应的字符。优势首先就是相比UTF-32节约空间，短字符无需4个字节编码。

还要注意UTF-8的单字节编码，正好就是ASCII的编码形式。也就是说，一个纯ASCII字符串放到UTF-8中处理是不会报错，可以正常处理的。由于ASCII广泛应用，UTF-8的这个特点使其可以兼容ASCII，方便应用逐步升级。现在UTF-8已经是一个应用最广泛的Unicode编码方式了。注意UTF-8不兼容Latin-1，Latin-1值为128以及上的字符，在UTF-8中需要两字节表示。我们举例的第二个字符ù就是一个Latin-1值和UTF-8不相等的例子。

### UTF-16
在Unicode字符集创建初期，大家认为世界上大部分字符只需要16位2个字节就能装的下，因此设计了一种定长2字节的编码方式UTF-16。但随着字符集的不断扩充，大家发现2个字节远远不够，因此Unicode字符集进行了扩充，定长的UTF-16就装不下了。这时候UTF-16更改了设计，变成了一种变长编码方式。这就是UTF-16的由来。

UTF-16的长度分为两种，2字节和4字节，形式如下：

| 字节长度 | 二进制编码形式 |
| - | - |
| 2字节 | xxxxxxxx xxxxxxxx |
| 4字节 | 110110xx xxxxxxxx 110111xx xxxxxxxx |

UTF-16编码首先也需要将Unicode码点表示成二进制形式，但注意不要所有前缀0。如果二进制形式位数小于等于16，即两个字节可以容纳，就直接使用2字节形式表示即可，前面补充0。如果二进制形式位数大于16，则需要走下面的流程：

1. 将Unicode码点值减去0x10000，即1 00000000 00000000。例如Unicode码点最大是0x10FFFF = 1 0000 11111111 11111111，减去0x10000就是0xFFFFF = 1111 11111111 11111111。因此减去后，二进制位最大是20位。
2. 如果二进制值小于20位，则在前面补0，补到长度为20位。
3. 将20位分为两部分，第一部分10位为高位，第一部分10位为低位。
4. 第一部分10位前面补充6个二进制位为高位代理，二进制值如上表，对应16进制为0xD800。第二部分10位前面也补充6个二进制位为低位代理，二进制值如上表，对应16进制为0xDC00。最后切成的四个字节即可。

UTF-16通过使用高位代理和低位代理的形式，让UTF-16支持了更长位数的Unicode字符集。但我们发现这两个代理本身也可以被2字节的UTF-16表示，这样会产生冲突，字符含义不明。因此Unicode字符集将0xD800-0xDBFF和0xDC00-0xDFFF这些代理可能出现的2048个值禁止使用，从而兼容了UTF-16编码方式。

在Unicode早期UTF-16由于定长编码使用较多（当时叫UCS-2），但是由于字符数量越来越多，以及不兼容ASCII等特点，UTF-16逐渐被UTF-8代替。注意UTF-16也不兼容ASCII，同时如果在字节流的中间位置读取字节，是无法定位字符起点的，除非能找到四字节的形式。

## bytes_to_unicode
### 乱码问题
下载Qwen3模型目录之后，我们准备研究一下它的词表相关文件。首先看到了vocab.json。这是一个Object结构，其中key表示token对应的文案，value则是tokenId。但我们观察文件，发现里面并没有一个汉语字符，看起来都是英文字符和一些乱码。文件内容图如下：

​![](/2026/vocab-3.png)

要知道Qwen3模型支持包括中文在内的上百种语言，按道理词表中应该有中文字符才对。之所以出现“乱码”，是不是因为我们打开方式不对，需要用特殊工具或者程序读取，还是打开的时候编码方式不正确？

我们打开方式是正确的，这并不是乱码，而是约定展示的字符。文本数据给分词器分词前，都会转成UTF-8的格式，因此不存在编码方式不对。

之所以看起来像乱码，是因为词表中的绝大部分字符都被叫做“bytes_to_unicode”（字节到Unicode映射）的映射方式进行转换，转换后就是这个样子。因此如果想要查看和了解大模型中的词表文件，首先需要了解这个映射方法。

### 映射关系
仔细观察vocab.json文件内容，发现这次token可以被分为两部分：第一部分是tokenId序号为0-255的前256个词，这些词都是单个字符组成的。第二部分是tokenId序号为256-151642的词，其中每个词都是由多个字符表示的，且每个字符都能在前256个词中找到。即第二部分的每个词，都是由第一部分的字符组合而成的。再仔细观察第一部分的256个词，发现有点像ASCII编码，但是字符顺序和ASCII不一样，且里面还包含一些ASCII中没有的字符，例如Ġ和Ċ等。

到这里，相信大家都猜到一些东西。没错，前256个词实际上表示256个单字节字符。第二部分的所有词都是多字节字符，例如汉字，它在UTF-8中表示位3个字符，因此在词表中就由三个字节表示。例如：

```
汉字：我
UTF-8字节值：230 136 145
UTF-8字节16进制：E6 88 91
对应字符：æ Ī ĳ
对应词为：æĪĳ
词表中位置："æĪĳ": 35946
```

因此，分词器拿到一个多字节字符时，会将其拆解成字节，然后用单字节token来表示。但是我们注意到，tokenId为230或229的字符，并不是æ。这是因为，0-256个字符的字节值的顺序和tokenId序号的顺序是没有关系的。例如：

```
小写字母a
字节值(ASCII值)：97 tokenId序号：64
数字0
字节值(ASCII值)：48 tokenId序号：15
```

有一张映射表可以换算ASCII值和tokenId序号，这个表格如何生成会在后面介绍，但为了方便理解，这里先给出表格部分内容。为什么要用这样一张表来换算，而不是将字节值与tokenId序号统一成一个值呢？这是历史原因，因为大模型起步时有人这么做了，所以后面约定俗成就都这么做。

| 字符表示 | 字节值 | tokenId序号 | 是否ASCII |
| - | - | - | - |
| a | 97 | 64 | ✓ |
| 0 | 48 | 15 | ✓ |
| æ | 230 | 162 | ✕ |
| Ī | 136 | 230 | ✕ |
| ĳ | 145 | 239 | ✕ |

但ASCII字符中还有很多不可见字符以及控制字符，例如空格，回车，制表符等等。这些字符被替换成了其它“可见字符”，例如上面表格中的后几个字符。注意这些可见字符并不在ASCII字符集中，而是对应UTF-8中的多字节字符。

```
字母æ
tokenId序号：162
对应词表中字节值：230
UTF-8字节值：195 166
UTF-8字节16进制：C3 A6

字母Ī
tokenId序号：230
对应词表中字节值：136
UTF-8字节值：196 170
UTF-8字节16进制：C4 AA
```

那么选哪些可见字符来表示0-255这些字节值中的不可见字符呢？事实上这也是一个表格约定的，而且选择这些字符也是约定俗成的，是因为大模型起步时有人这么做了，所以后面大家都这么做。这里有点绕，我再来梳理一下前256个token的逻辑：

1. ASCII字符集中的可见字符，例如字母数字等，原样在词表中展示。但是字节值与tokenId不对应，需要一个转换表。
2. 字节值0-255中的不可见字符，例如换行空格等，会让另一个可见字符来表示，字节值和可见字符有一个对应关系表。注意字节值和tokenId编号的转换，还要参考前面的转换表。因此这里有两层转换。

这时候有人会好奇，既然不可见字符使用了多字节字符来表示，那么会不会和这个“原本的多字节字符”冲突呀，即字母æ被tokenId序号162占用了，用来表示字节值230，但字母æ实际上是多字节字符，æ本身也应该被在词表中被表示出来。

实际上是不会冲突的，注意我们前面说的“分词器拿到一个多字节字符时，会将其拆解成多个字节，然后用单字节token来表示。”因此æ本身在词表中是一个两字节字符Ã¦。对应的查找过程如下：

```
字母æ
UTF-8字节值：195 166
查字节值与tokenId转换表：195对应127 166对应99
查tokenId与字符转换表：127对应Ã 99对应¦
最后合并为 Ã¦
```

这就是为什么我们看词表中，没有一个中文，全都是ASCII字符和“乱码”的原因。这些映射关系虽然方便了人眼直接查看和用JSON表示，但实际上增加了理解成本，我个人认为不是很好用。但这是大模型起步时，GPT-2于2019年首创的映射方法，对应的映射关系函数名叫做bytes_to_unicode。这个映射关系虽然是约定俗成，但后来大家都使用这种方法，而且transformers等大模型训练推理工具内部也集成了这个方法，因此也就成了现在的样子。

### 映射代码实现
前面描述的映射关系，是bytes_to_unicode这个函数提供的，这一节我们探究一下函数实现，看看转换关系是如何生成的。首先直接给出bytes_to_unicode的源码：

```python
def bytes_to_unicode():
  bs = list(range(ord("!"), ord("~") + 1)) + \
    list(range(ord("¡"), ord("¬") + 1)) + \
    list(range(ord("®"), ord("ÿ") + 1))
  cs = bs[:]
  n = 0
  for b in range(2**8):
    if b not in bs:
      bs.append(b)
      cs.append(2**8 + n)
      n += 1
  cs = [chr(n) for n in cs]
  return dict(zip(bs, cs))
```

理解这段代码，首先需要知道几个Python内置函数的作用：

* `ord(c)` 返回字符c对应的Unicode码点数字。例如：`ord('a') = 97`
* `2**8` 幂运算，即2^8 = 256
* `chr(n)` 返回Unicode码点数字n对应的字符。例如：`chr(97) = 'a'`
* `zip(a1, a2)` 将入参两个序列同一下标的元素两两组合成一个元组序列生成器。例如：`list(zip([1,2,3], [4,5,6])) = [(1,4),(2,5),(3,6)]`
* `dict(zip(a1, a2))` dict接受zip返回的生成器，每个元素认为是(key, value)，生成dict对象。`dict(zip([1,2,3], [4,5,6])) = {1:4,2:5,3:6}`

```python
bs = list(range(ord("!"), ord("~") + 1)) + \
  list(range(ord("¡"), ord("¬") + 1)) + \
  list(range(ord("®"), ord("ÿ") + 1))
cs = bs[:]
print(bs)

# 输出结果
[33, 34, ..., 125, 126, 161, 162, ..., 171, 172, 174, 175, ..., 254, 255]
```

首先看函数2-4行，创建了一个bs数组。数组内容为三段字符对应Unicode码点值数组的拼接。这些字符有什么特点？观察Latin-1字符表，发现正好是Latin-1字符集中的全部可展示字符，前面Latin-1的介绍中最后也提到了这些字符。我们将这些字符值输出到bs中。这些可展示字符与对应的Unicode码点值就直接作为字节值在词表中展示。cs则是复制了一份bs中的内容。后面的bs数组表示字符所代表的字节值；cs表示对应展示的字符。

```python
n = 0
for b in range(2**8):
  if b not in bs:
    bs.append(b)
    cs.append(2**8 + n)
    n += 1
print(bs)
print(cs)
print(n)
cs = [chr(n) for n in cs]
print(cs)
dict(zip(bs, cs))

# 输出结果
[33, 34, ..., 125, 126, 161, 162, ..., 171, 172, 174, 175, ..., 254, 255, 0, 1, ..., 31, 32, 127, 128, ..., 159, 160, 173]
[33, 34, ..., 125, 126, 161, 162, ..., 171, 172, 174, 175, ..., 254, 255, 256, 257, ..., 322, 323]
68
['!', '"', ..., '}', '~', '¡', '¢', ..., '«', '¬', '®', '¯', ..., 'þ', 'ÿ', 'Ā', 'ā', ..., 'ł', 'Ń']
```

这一段是一个从0到255的循环，正好对应一个字节中的所有值，但前面已展示字符已经处理过，因此过滤掉，只处理Latin-1中的非展示字符。对于每个非展示字符，有一个计数器，每找到一个前进一步。非战时字符，对应在词表中展示的字符的Unicode码点就是这个计数器+256。一共68个非可展示字符，因此对应Unicode码点的范围是U+0100 – U+0143，对应拉丁文扩展-A部分，全都是可展示字符。同时它们所表示的字符值，还是“Latin-1”中非展示字符的字符值。因此我们看输出中前两个数组，bs表示字符值本身，cs表示字符值在词表中展示的字符对应的Unicode码点。这些字符都被添加到了数组的最后。

然后将cs数组的每个元素转换为对应的字符本身，看最后一个输出数组。到这里，cs和bs就有了一一对应的关系，cs为词表字符值，bs为对应展示的字符。

```python
print(dict(zip(bs, cs)))

# 输出结果
{
  33: '!', 34: '"', ..., 125: '}', 126: '~',
  161: '¡', 162: '¢', ..., 171: '«', 172: '¬',
  174: '®', 175: '¯', ..., 254: 'þ', 255: 'ÿ',
  0: 'Ā', 1: 'ā', ..., 31: 'ğ', 32: 'Ġ',
  127: 'ġ', 128: 'Ģ', ..., 159: 'Ł', 160: 'ł',
  173: 'Ń'
}
```

最后一句是将bs,cs两个数组元素一一对应，组成一个dict对象，方便查找。这个dict的key是词表字符值，value为对应的展示字符。到这里函数就结束返回了。但是到这里仅仅是一张表，另一张tokenId与着256个字符的对照关系呢？实际上，bs/cs的数组下标/dict的顺序，就是tokenId的值。这里我们三个数组一起列举出来：

```python
# bs 词表字符值
[33, 34, ..., 125, 126, 161, 162, ..., 171, 172, 174, 175, ..., 254, 255, 0, 1, ..., 31, 32, 127, 128, ..., 159, 160, 173]
# cs中间态 可展示字符对应的Unicode码点
[33, 34, ..., 125, 126, 161, 162, ..., 171, 172, 174, 175, ..., 254, 255, 256, 257, ..., 322, 323]
# cs 可展示字符
['!', '"', ..., '}', '~', '¡', '¢', ..., '«', '¬', '®', '¯', ..., 'þ', 'ÿ', 'Ā', 'ā', ..., 'ł', 'Ń']
# tokenId序号
[0, 1, ..., 254, 255]
```

看起来好像有点随意，但就是这么顺序分配tokenId序号的。我们注意cs中间态数组，发现这是个递增数组，即这些可展示字符在数组中的顺序是根据Unicode码点递增排列的。我们对应到vocab.json中的词表dict，发现前256个字符对应的Unicode码点和tokenId序号都是上升的，排序一致。

## 词表文件介绍
Qwen3模型中，涉及词表和分词器相关的文件有四个：vocab.json, merges.txt, tokenizer_config.json, tokenizer.json 下面简单介绍一下，每个文件包含哪些内容。

### vocab.json
vocab.json文件是一个tokenId和对应文案的转换表，里面是一个JSON对象，key为token对应的字节值字符串，value为对应的tokenId。

![](/2026/vocab-3.png)

注意里面不包含特殊作用的额外token。

### merges.txt
merges.txt里面包含了大模型分词时的合并规则，也是词表本身创建时合并的历史记录。首先介绍一下文件内容：

第一行表示版本号0.2。但事实上只有0.2这一个版本，再也没有别的版本了，因此这一行可以直接忽略。第二行开始的每一行，是词表的一条合并规则。一行中有用空格分隔的两个词，我们称其为A和B。这两个词以及这两个词的合并字符串AB，全都是词表中的token。

![](/2026/vocab-4.png)

在大模型分词时，首先将字符串拆分成字节序列，然后使用bytes_to_unicode转换成字节值字符的表示形式，然后将每个字符都转换为token。如果两个相邻的token刚好符合merges.txt中的一条A和B规则，那么这两个token就会被合并为AB这个合体token。这个转换会一直进行，直到再也无法合并为止。

注意这些规则有优先级，靠前的规则优先级（rank）更高。如果同时匹配多个规则，则应用优先级高的规则。即从前往后查找merges.txt，以匹配的第一个规则为准。

事实上，词表本身的创建也是这个过程，首先从单字节token开始，一步一步合并为多字节，生成一个token。每一次合并都会在merges.txt留下一条合并规则。因此词表中所有多字节token，都能在merges.txt找到被合并的那条规则。（除了额外token）

### tokenizer_config.json
tokenizer_config.json是分词器和模型相关的配置文件，一般transformers等大模型工具读取，用来识别分词器类型，提供对话模板，特殊token，一些其他配置等。tokenizer_config.json的配置内容如下：

![](/2026/vocab-5.png)

* add_bos_token 是否自动在开头加 bos_token(序列起始token)
* add_prefix_space 分词前是否自动在输入字符串的最前面加空格
* additional_special_tokens 特殊token列表
* added_tokens_decoder 不在vocab.json中的额外token定义
* bos_token 序列起始token
* chat_template 对话模板定义
* clean_up_tokenization_spaces 解码（token序列转换为文本字符串）时，是否删除多余的空格，例如标点符号之前
* eos_token 序列结束token
* errors 解码时如果无法转换为合法的utf-8字符时的行为，replace表示用“�”即U+FFFD替代非法字符
* model_max_length 分词器支持的最长序列token数
* pad_token 填充标记token 将不同用户的输入拼起来一起给大模型批量处理时，需要先将输入同意成一样长，中间填充pad_token
* split_special_tokens 如果用户的正常输入中出现了和特殊Token完全匹配的子串，是作为普通token处理，还是作为特殊token处理。false表示作为特殊token处理
* tokenizer_class 分词器类名 指示大模型应该选中哪种预设的分词器工具
* unk_token 未知Token，当输入字符串中出现了无法被此表表示的字符时，会用这个token代替。Qwen3采用字节级别分词，不会出现这种场景

其中added_tokens_decoder和additional_special_tokens等配置是额外词表相关。chat_template对话模板则是我们的输入字符串需要先套入模板，然后才能提交给分词器处理。这些我们会在后面单独说明.

### tokenizer.json
tokenizer.json是另一部分的分词器配置。为什么同一个模型，分词器要分两个配置文件呢？这是因为tokenizer_config.json是大模型工具读取的，和模型相关的配置；tokenizer.json是分词器独立的配置，可以脱离transformers等大模型工具，直接由独立的分词器读取并进行分词。

![](/2026/vocab-6.png)

* version 配置版本，目前为1.0版
* truncation truncation输入token超长时截断配置，null表示无需截断
* padding batch批量处理时如何补齐长度，null表示不启用补齐
* added_tokens 额外token列表，与tokenizer_config.json的added_tokens_decoder配置格式不同，但实际含义一致
* normalizer 分词前对文本进行规范化处理，具体方法和作用后面单独描述
* pre_tokenizer 分词器预切分配置
* post_processor 分词器后处理配置
* decoder 解码器配置
* model 词表数据和分词算法配置
  * type 指定分词算法
  * dropout BPE Dropout概率
  * unk_token 未知Token
  * continuing_subword_prefix “非词首子词”的前缀，目前用不到
  * end_of_word_suffix “词尾子词”的前缀，目前用不到
  * fuse_unk 是否合并连续的未知Token，合并则仅输出一个
  * byte_fallback 当字符不在词表中时，是否按UTF-8字节拆成字节级Token Qwen3已经是字节级别token，所以肯定在词表中
  * ignore_merges 为true则如果预分词片段本身就是词表中的Token，就不再尝试BPE合并
  * vocab vocab.json文件内容
  * merges merges.txt文件内容

由于tokenizer.json已经包含了vocab和merges，因此那两个独立文件不需要读取。大模型只需要读取tokenizer.json和tokenizer_config.json即可获取词表数据和分词器配置。

其余包含了一些分词器算法配置和特殊case形式等，这个我们后面讲算法的时候再来描述。注意由于是不同的工具使用，因此tokenizer.json和tokenizer_config.json两个文件中有一些重复定义的数据。

## 额外token
### 额外token介绍
tokenizer_config.json文件的added_tokens_decoder属性中，包含26个额外的token定义。这些token并不在vocab.json和merges.txt中，因此并不是用分词算法生成出来的token，而是人工定义的词表字符串的token，每个都有特殊的作用。其中包含文本结束符，工具调用符，思考标记符等等。

这些额外token并不是直接给用户看的，而是一种控制符号，指示模型或者Agent识别对应的场景或做出对应的行为。每个额外token对应的字符串都是人工定义的，尽量不和用户的输入相同。而且在分词器分词之前，需要首先对输入字符串查找，将额外token先识别出来。

每个token的含义我们下面用表格单独介绍，这里首先介绍一下added_tokens_decoder中这些token的属性含义：

* content 额外token对应的字符串，其中每个字符都是ASCII
* lstrip 额外token的左边有空白符号时，是否将空白符号删除，不独立编码
* rstrip 额外token的又边有空白符号时，是否将空白符号删除，不独立编码
* normalized 分词前预处理方法(tokenizer.json的normalizer配置)在额外token查找之前(true)还是之后(false)进行
* single_word 是否仅作为独立单词时才匹配。即如果额外token和别的单词字母之间无符号时，true不会将其作为额外token；false反之。例如特殊token为"ing"，working就是非独立单词场景。但Qwen3中所有额外token都被尖括号包裹，不会形成非独立单词，因此本配置无效。
* special 是否为特殊token，一般是推理引擎使用。推理时设置skip_special_tokens=True，会将特殊token过滤掉再输出。

lstrip,rstrip,normalized,single_word这四个属性在所有的额外token中都是false，我们可以直接忽略。Qwen3的特殊token有对话开始结束/文本结束三个，这三个都是推理引擎使用的，无需暴露给Agent。以及Qwen3用不到，为了兼容多模态版本提供的视觉token。

观察额外token的content字符串，发现特殊token一个有三种形式：`<|xxx|>`这是从GPT-2时代默认的特殊token表示形式，用户输入和代码中基本不会出现这种结构。`<xxx></xxx>`，这里类似于XML的一对闭合标签形式，作用于需要选定一个文本范围的场景，例如思考模式/工具调用等。之所以用XML的形式，是因为要发给Agent处理，方Agent解析数据。

### 额外token表
简单介绍一下每一个额外token的属性和作用。

| 字符串 | tokenId | special | 作用 |
| - | - | - | - |
| `<\|endoftext\|>` | 151643 | 是 | 文档级EOS，预训练标识文本结束 |
| `<\|im_start\|>` | 151644 | 是 | 对话轮次起始符 |
| `<\|im_end\|>` | 151645 | 是 | 对话级EOS，标识单次对话结束 |
| `<\|object_ref_start\|><\|object_ref_end\|>` | 151646 151647 | 是 | 视觉模型使用，标识对象引用范围 |
| `<\|box_start\|><\|box_end\|>` | 151648 151649 | 是 | 视觉模型使用，边界框坐标 |
| `<\|quad_start\|><\|quad_end\|>` | 151650 151651 | 是 | 视觉模型使用，四边形四点坐标 |
| `<\|vision_start\|><\|vision_end\|>` | 151652 151653 | 是 | 视觉模型使用，视觉内容边界 |
| `<\|vision_pad\|>` | 151654 | 是 | 视觉模型使用，视觉序列padding填充 |
| `<\|image_pad\|>` | 151655 | 是 | 视觉模型使用，图像padding填充 |
| `<\|video_pad\|>` | 151656 | 是 | 视觉模型使用，视频padding填充 |
| `<tool_call></tool_call>` | 151657 151658 | 否 | 工具使用，中间传入JSON参数 |
| `<\|fim_prefix\|>` | 151659 | 否 | 代码补全使用，标识光标前的代码在这个token之后 |
| `<\|fim_middle\|>` | 151660 | 否 | 代码补全使用，识光标后的代码这个token之前 |
| `<\|fim_suffix\|>` | 151661 | 否 | 代码补全使用，标识光标位置 |
| `<\|fim_pad\|>` | 151662 | 否 | 代码补全使用，代码padding填充 |
| `<\|repo_name\|>` | 151663 | 否 | 代码仓库补全使用，标识仓库名 |
| `<\|file_sep\|>` | 151664 | 否 | 代码仓库补全使用，标识文件 |
| `<tool_response></tool_response>` | 151665 151666 | 否 | 工具使用，中间传入调用结果 |
| `<think></think>` | 151667 151668 | 否 | 思考模式的起始与结束 |

其中前三个是我们最熟悉的起始结束相关token，在之前大模型部署，屏蔽token算法中均有提到。由于我们下载的Qwen3是没有视觉部分的，因此视觉模型相关token在这里无任何作用，仅作为和其它模型保持词表一致的兼容性使用。

代码补全场景指的是使用VSCode等代码编辑工具自动补全代码使用，即光标放到代码中某个位置，插件会自动生成代码供选择，选择接受即可写到文件中。因为光标位置在文件中间，因此需要额外标识。代码仓库补全，指的是一个在多文件的代码工程中修改，工程中的代码文件会互相引用，补全时需要参考其它文件。代码补全相关场景后面会单独描述。最后的think是思考模式的标识，Agent将这两个标签内容作为思考模式的输出，提供给用户。

## 对话模板
### Jinja模板语法
Qwen3中的对话模板，是使用Jinja2编写的，想要了解大模型对话模板，需要先了解Jinja2。Jinja2是基于Python编写的模板引擎，常见于Web服务开发，即经常用来编写HTML网页的模板。Jinja2是Python的包名，目前版本号已经是3.x了。首先我们在Python中试用一下Jinja2：

```python
from jinja2 import Template

t_str = """
你好，我是{{ name }}！
我有{{ messages | length }}句话你说：
{% for mes in messages -%}
{{ loop.index }}: {{mes}}
{% endfor -%}
"""
chat_template = Template(t_str);
prompt = chat_template.render(
    name='jzplp',
    messages=['今天天气很好', '适合学习大模型', '这是模板数据']
)
print(prompt)

""" 输出结果
你好，我是jzplp！
我有3句话你说：
1: 今天天气很好
2: 适合学习大模型
3: 这是模板数据
"""
```

可以看到，Jinja的使用非常简单，首先定义一个字符串模板，里面可以包含一些简单的逻辑功能。渲染时提供对应的数据，就能得到对应的渲染结果字符串。这里简单介绍一下Jinja2的模板语法，这些语法会在对话模板中使用到。首先在Jinja中有三种定界符，可以用来输出表达式或者实现简单的控制逻辑等：

| 定界符格式 | 举例 | 作用 |
| - | - | - |
| `\{\{ ... }}` | `\{\{ a+b }}` | 输出变量或者表达式的值 |
| `\{% ... %}` | `\{% if a == 0 %}...\{% endif %}` | 控制语句，例如if或for等 |
| `\{# ... #}` | `\{# 注释语句 #}` | 注释，不会输出到结果中 |

```jinja
{# if条件判断 #}
{% if a == 0 %}
a为0时要要输出的内容
{% elif a == 1 %}
a为1时要要输出的内容
{% else a == 1 %}
a为其他值时要要输出的内容
{% endif %}

{# for循环 #}
{% for mes in messages -%}
  {# 循环内通过loop对象可获取循环变量：
    loop.index 当前循环次数（从1开始）
    loop.index0 当前循环次数（从0开始）
    loop.first 当前是否是第一次循环
    loop.last 当前是否是最后一次循环
    loop.cycle('odd', 'even') 按照循环次数一个一个返回参数，这里第一次返回odd，第二次even；第三次odd等
    loop.length 循环的序列总长度
  #}
  {{ loop.index }}: {{mes}}
{% endfor -%}

{# 过滤器 用法 {{ object | filter }} #}
{# 返回序列长度 #}
{{ messages | length }}
{# 拼接序列 #}
{{ [1,2,3] | join(',') }} {# 输出 1,2,3 #}
{# 将数据转为JSON字符串 #}
{{ {'a': 1} | tojson }} {# 输出 {"a": 1} #}

{# 可以对Python对象使用Python中的方法 #}
{{ "abc".startswith('a') }} {# 输出 True #}
{{ "abc".endswith('a') }} {# 输出 False #}


{# 数组切片，和Python语法基本一致 seq[start:stop:step] #}
{# start起始下标 end 重点下标 step 步长 #}
arr[::-1] {# 反转数组 若arr为[1,2,3], 则输出为[3,2,1] #}

{# 判断属性是否存在 #}
{{ a is defined }}
```

Jinja模板中间的控制语句本身是不输出内容的，但这些语句经常独占一行，造成Jinja渲染后也会有空行。还有一些为了模板方便阅读而增加的空格，缩进等，都会在渲染后输出。Jinja的定界符可以跟一个“-”符号（中间不能有空格），表示清除输出中这些空白符号，三种定界符都可以使用。注意渲染数据本身带来的空白并不会被去掉。

```jinja
{# 去掉这个定界符之前的所有空白字符，直到遇到非空白字符为止 #}
{%- xxx %}
{# 去掉这个定界符之后的所有空白字符，直到遇到非空白字符为止 #}
{{ xxx -}}
{# 前后都去掉 #}
{#- xxx -#}
```

Jinja中还可以使用set定义变量，更新变量值与定义变量是同一语法。同时变量有作用域限制，即在for循环内部定义的变量，只在单次循环中有效。如果希望定义作用域内部也可赋值的变量，需要使用namespace方法。

```jinja
{# 解包赋值 #}
{% set a = 1 %}
{# 解包赋值 #}
{% set b, c = [2, 3] %}
{# 重新设置值 #}
{% set a = 4 %}

{% for mes in messages -%}
  {# 循环内可读外部变量 #}
  {{ a }} {# 输出 4 #}
  {% set a = a + 1 %} {# 只在单次循环内生效 #}
{% endfor -%}
{{ a }} {# 输出 4 #}

{# 使用namespace方法定义变量，可以做到属性赋值(普通变量不支持)+作用域内部赋值 #}
{% set f = namespace(count=1, g=0) %}
{% for i in range(5) -%}
  {% set f.count = f.count + 1 %}
{% endfor -%}
{{ f.count }} {# 输出 6 #}
```

其中普通变量属性赋值或者根据数组下标赋值，都是Jinja不支持的。因此Jinja虽然有一点编程语言特点，但限制还是非常多的，但是在Web服务端作为页面模板和大模型场景下作为对话模板，还是可以胜任的。这里仅仅讲了少部分Jinja模板语法，如果感兴趣，可以自行查看相关文档。

### 对话模板
了解完Jinja模板语法之后，我们正式研究一下对话模板。我们首先分析一下普通对话模板，即没有工具调用部分的模板作用。这里把对话模板文本放到独立的Jinja文件中，然后格式化代码并使用VSCode插件高亮。最后删除工具调用部分，对话模板形式如下：

![](/2026/vocab-7.png)

模板可以直接使用前面对应的Jinja2渲染的Python代码直接渲染，渲染数据所需数据示例和结果如下：

```python
from jinja2 import Template

t_str = open('./chat_template1.jinja').read()
data = {
  "messages": [
    {"role": "system", "content": "你是一个有帮助的助手。"},
    {"role": "user", "content": "你好"},
    {"role": "assistant", "content": "你好！有什么可以帮你？"},
    {"role": "user", "content": "请解释一下重力。"},
    {"role": "assistant", "content": "重力是物体之间相互吸引的力。", "reasoning_content": "先给出简明定义"},
    {"role": "user", "content": "再举一个例子"},
    {"role": "assistant", "content": "<think>\n苹果落地最直观。\n</think>\n比如苹果从树上掉下来。"}
  ],
  "add_generation_prompt": True,
  "enable_thinking": True
}
chat_template = Template(t_str);
prompt = chat_template.render(**data)
print(prompt)

""" 输出结果
<|im_start|>system
你是一个有帮助的助手。<|im_end|>
<|im_start|>user
你好<|im_end|>
<|im_start|>assistant
你好！有什么可以帮你？<|im_end|>
<|im_start|>user
请解释一下重力。<|im_end|>
<|im_start|>assistant
重力是物体之间相互吸引的力。<|im_end|>
<|im_start|>user
再举一个例子<|im_end|>
<|im_start|>assistant
<think>
苹果落地最直观。
</think>

比如苹果从树上掉下来。<|im_end|>
<|im_start|>assistant
"""
```

其中包含三个字段：messages表示用户和大模型多轮对话的数据序列；add_generation_prompt表示是否在输出中包含下一轮模型回复的起始标记；enable_thinking表示模型要不要开启思考模式。messages中每个元素的role表示对话的角色：user是用户；assistant是大模型；system是最开始给模型注入的系统提示。content表示对应角色的对话内容；reasoning_content是模型思考内容；当然思考内容也可以直接放到content中，用think标签包裹。think标签就是之前提到的额外token。

再观察输出结果，发现每一轮对话内容都符合特殊的格式，即`<|im_start|>角色\n对话内容<|im_end|>\n`。注意这里的im_start和im_end就是前面提到的对话轮次起始/结束的额外token。大模型就是读取我们使用对话模板渲染后生成的字符串数据（再经过分词器分词）来获取对话上下文内容的。这里再根据前面对话模板中的行号，简单讲解一下模板逻辑：

* 1-3行：第一轮对话如果是系统提示，则按照结构输出
* 4-11行：找出最后一次用户的输入，元素下标记录到last_query_index中。这里先将messages倒序遍历，找到第一个content有值的user数据。无工具调用时，一般就是最后一条。
* 12-41行：遍历messages，渲染每条对话
  * 13-17行：设置content变量，放入本条对话数据
  * 18-19行：如果角色是用户，或者是非首条的系统（一般不会出现），则按结构输出
  * 20-40行：如果角色是模型时
    * 21-29行：如果本条对话有reasoning_content数据则直接使用；如果content中存在思考标签，则将其从content中分离出来，作为reasoning_content。注意标签本身被丢弃了。注意这里要求think标签在前，模型真正的输出在后，否则模板会解析错误。
    * 30-36行：如果当前数组下标大于最后一个用户输入的对话下标，即用户最后输入问题的轮次之后，还会存在模型的输出数据（如果这时候被放入模型要求输出，则一般只有工具调用会出现）。此时如果存在思考模式数据，则输出思考模式标签+思考数据，后跟模型回复内容。如果是最后一条但不存在思考模式数据，则也要输出空的思考标签。前面都不符合则按结构输出
    * 37-39行：30-36行的false场景下，正常按照结构输出，但忽略思考数据，不输出。
* 42-47行：如果add_generation_prompt为真，则输出下一轮模型回复的起始标记。如果enable_thinking为False，则在始标记中增加think标签。对模型来说，此时本轮已经“输出过思考模式标签”，就不会再次生成了。这样模型本身就不会输出思考数据了。

通过对模板的分析可以看到，思考模式数据只有很少的情况下会输出，一般都是被直接忽略，不作为上下文的。因此messages数据中，实际上也不需要存储思考数据。

### 工具调用模板
纯对话模板中，恢复增加工具调用部分，就是Qwen3模型用的完整模板了，整个模板数据如下图：

![](/2026/vocab-8.png)
![](/2026/vocab-9.png)

首先提供下渲染模板所需数据的示例，重点在工具调用部分：

```python
import json
from jinja2 import Environment

# ensure_ascii=False 保留中文原文，不转Unicode字符
def tojson(x, ensure_ascii=False):
    return json.dumps(x, ensure_ascii=ensure_ascii)

t_str = open("./chat_template.jinja", encoding="utf-8").read()
data = {
    "tools": [
        {
            "type": "function",
            "function": {
                "name": "get_weather",
                "description": "获取指定城市天气信息",
                "parameters": {
                    "type": "object",
                    "properties": {
                        "city": {"type": "string", "description": "城市名称"},
                    },
                },
            },
        },
        {
            "type": "function",
            "function": {
                "name": "get_time",
                "description": "获取指定城市的当前时间",
                "parameters": {
                    "type": "object",
                    "properties": {
                        "city": {"type": "string", "description": "城市名称"}
                    },
                },
            },
        },
    ],
    "messages": [
        {"role": "system", "content": "你是一个人工智能的助手。"},
        {"role": "user", "content": "北京现在天气怎么样？几点了？"},
        {
            "role": "assistant",
            "content": "",
            "reasoning_content": "用户同时询问天气和时间，需要调用两个工具。",
            "tool_calls": [
                {"function": {"name": "get_weather", "arguments": {"city": "北京"}}},
                {"function": {"name": "get_time", "arguments": '{"city": "北京"}'}},
            ],
        },
        {
            "role": "tool",
            "content": '{"city": "北京", "condition": "晴"}',
        },
        {"role": "tool", "content": '{"city": "北京", "time": "14:30"}'},
        {
            "role": "assistant",
            "content": "北京现在晴，18度，当地时间 14:30。",
            "reasoning_content": "工具结果已齐全，整理回答。",
        },
    ],
    "add_generation_prompt": True,
    "enable_thinking": True,
}

# 创建Jinja环境
env = Environment()
# 用自定义的tojson覆盖内置过滤器
env.filters["tojson"] = tojson
# 从模板字符串编译出模板对象
chat_template = env.from_string(t_str)
prompt = chat_template.render(**data)
print(prompt)
```

首先注意我们换了渲染方法，这是因为Jinja2默认的tojson方法会将其中的中文字符转为Unicode字符形式，效果是这样：`{"description": "\u83b7\u53d6`。模型直接读Unicode字符，效果肯定是下降的，因此在推理引擎中都会自定义tojson方法，这里我们也模仿推理引擎创建Jinja环境，覆盖tojson。

然后我们查看渲染数据，首先多了一个tool参数，它的作用是描述Agent支持哪些工具。其中function是固定格式。其中name为工具名称；description为给大模型看的工具作用描述；parameters为JSON Schema，描述了调用工具所需入参的JSON规范。本例中列出了两个工具，查看天气和时间。

messages参数也有变化。assistant角色中新加了一个参数：tool_calls。它表示模型当前希望调用的工具列表，可以并行调用多个工具。function是固定形式，其中name为调用的工具名称，arguments为提供给工具的参数。然后多了一个角色tool，它表示Agent接收工具调用之后，返回的调用结果输出。content中是字符串形式的JSON数据。

我们注意到角色tool的输出中并没有工具名称或者id，那并行调用多个工具时，模型如何区分这是哪次工具调用的输出呢？答案是按照工具调用的顺序。首先assistant在tool_calls之后，需要等待工具调用完成，中间不能有其它对话。（如果此时用户输入了内容，就要等工具调用完成，或者抛弃工具调用任务）每个工具调用完成的时间不一致，但是在messages中回复的顺序必须和tool_calls中的顺序一致，即第一个调用的结果第一个输出；第二个调用的结果第二个输出。如果后面的工具提早返回了结果，则需要先等前面的工具输出到messages后再输出。通过这种方式，模型可以区分不同工具调用的结果。

两个工具结果返回给大模型之后，思考并根据工具调用结果，最终输出文案给用户。我们再看一下，这个例子的模板渲染结果：

```
<|im_start|>system
你是一个人工智能的助手。

# Tools

You may call one or more functions to assist with the user query.

You are provided with function signatures within <tools></tools> XML tags:
<tools>
{"type": "function", "function": {"name": "get_weather", "description": "获取指定城市天气信息", "parameters": {"type": "object", "properties": {"city": {"type": "string", "description": "城市名称"}}}}}
{"type": "function", "function": {"name": "get_time", "description": "获取指定城市的当前时间", "parameters": {"type": "object", "properties": {"city": {"type": "string", "description": "城市名称"}}}}}
</tools>

For each function call, return a json object with function name and arguments within <tool_call></tool_call> XML tags:
<tool_call>
{"name": <function-name>, "arguments": <args-json-object>}
</tool_call><|im_end|>
<|im_start|>user
北京现在天气怎么样？几点了？<|im_end|>
<|im_start|>assistant
<think>
用户同时询问天气和时间，需要调用两个工具。
</think>

<tool_call>
{"name": "get_weather", "arguments": {"city": "北京"}}
</tool_call>
<tool_call>
{"name": "get_time", "arguments": {"city": "北京"}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
{"city": "北京", "condition": "晴"}
</tool_response>
<tool_response>
{"city": "北京", "time": "14:30"}
</tool_response><|im_end|>
<|im_start|>assistant
<think>
工具结果已齐全，整理回答。
</think>

北京现在晴，18度，当地时间 14:30。<|im_end|>
```

可以看到输出很长，而且在第一条系统提示中，还包含了一些工具调用提示，其中包含一些英文描述，是我们的数据中没有。这里我们翻译一下：

* You may call one or more functions to assist with the user query.
* 你可以调用一个或多个函数来协助处理用户请求。
* You are provided with function signatures within `<tools></tools>` XML tags: `<tools>`
* 可用函数的声明放在 `<tools></tools>` 标签中。
* For each function call, return a json object with function name and arguments within `<tool_call></tool_call>` XML tags: `<tool_call>`
* 每次调用函数时，请返回一个 JSON 对象，写明函数名和参数，并放在 `<tool_call></tool_call>` 标签中。

通过翻译可以看到，这是在向大模型介绍工具调用功能。其中前两段英文后，就是tools数据中的两个工具声明的JSON字符串。后面是第三句英文，最后还跟着一个工具调用示例（并不是实际的工具调用）。看前面的对话模板，我们发现这些内容都是写死在对话模板中，固定提供给大模型的（除了工具声明）。

```
<tool_call>
{"name": <function-name>, "arguments": <args-json-object>}
</tool_call>
```

后面是正常对话流程，新增内容有`<tool_call>`是模型请求调用工具，`<tool_response>`是Agent工具调用结果的回复。这里再根据对话模板中的行号，简单讲解一下模板中工具调用相关逻辑：

* 1-12行：给出工具声明时，工具声明和系统提示一起输出
  * 2-5行：按照结构输出系统提示
  * 6行：输出前两句英文
  * 7-10行：将每个工具声明转成JSON字符串并输出
  * 11行：输出第三局英文和固定的工具调用示例
* 17-24行：找出最后一次用户的输入，元素下标记录到last_query_index中。注意假设用户输入包含`'<tool_response>`则认为是工具调用，不是用户输入。
* 25-83行：遍历messages，渲染每条对话
  * 33-71行：如果角色是模型时
    * 52-70行：模型输出中包含tool_calls工具调用请求，则对于每个工具调用处理
      * 54-56行：每个工具调用以及工具调用和content之间都要空行
      * 57-59行：模板同时支持tool_calls元素为function形式或者不使用function的形式（兼容性考虑）
      * 60-68行：将工具调用按照结构输出，前后包裹标签，中间构造了一个JSON字符串
  * 72-82行：如果角色是tool时
    * 73-75行：如果工具调用结果是第一条对话，或者上一条不是工具调用结果，则输出对话起始token以及user。
    * 76-78行：按照结构输出工具调用结果
    * 79-81行：如果工具调用结果时最后一条对话，或者下一条对话并不是工具调用结果，则输出对话结束token。

模板中最奇怪的地方在于，虽然数据角色是tool，但渲染给大模型时，角色改成了user。这可能也是历史原因和训练习惯导致。其它对话一般都是每一条message都有独立的对话起始结束token。但角色是tool时却不一样，它会把相邻的tool对话用起始结束token包裹起来，展示给大模型时是一条对话。这样做的原因和前面使用顺序识别工具调用结果的原因类似，是希望模型可以简单的接收工具调用结果。如果哪次返回一条模型就接收一条独立的对话，这样会让工具调用碎片化，让模型并行调用工具和分析对话成为更困难的任务。

## 规范化和预切分
介绍完了词表和对话模板后，我们终于可以了解分词器算法了。但在真正分词之前，首先要对输入的文本，即“语料”做规范化和预切分。这部分在生成词表和使用词表分词时都需要进行，且处理效果需要保持一致。

### 规范化
首先是规范化处理，对应tokenizer.json中的normalizer配置。type表示使用的规范化方法，有很多种方法可以选择，这里列举如下：

* NFD: 规范等价分解
* NFC: 规范等价组合
* NFKD: 兼容等价分解
* NFKC: 兼容等价组合
* Lowercase: 所有大写字母转小写字母
* StripAccents: 过滤属于标记类别的字符（本身是组合字符的需要先分解成两个字符，例如使用规范分解。否则不会被过滤）
* Strip: 移除文本开头或结尾的空白字符（通过strip_left和strip_right参数控制）
* Replace: 将文本中匹配pattern参数（字符串或正则表达式）的部分替换为指定的content参数
* Nmt: Google神经机器翻译的规范化流程
* BertNormalizer: BERT模型的规范化流程
* Precompiled: 将文本的每个字节映射为一个可见的Unicode字符
* Prepend: 在文本开头添加一个指定的前缀字符串
* Sequence: 组合工具，可以将多个规范化方法组合使用，且串联依次执行

这里先介绍一下配置形式，当只配置一种规范化方法时，可以像Qwen3那样用一个对象作为normalizer属性值。如果希望同时生效多种方法，需要使用Sequence工具，内部的normalizers属性是一个数字，可以包含多个配置对象，运行时会从前向后顺序执行，一个方法结束了之后，将处理过的语料输入给另一个规范化方法继续执行。同时和type同一层级可以设置该方法的参数。配置示例如下：

```python
# 单方法形式
{
  "normalizer": {
    "type": "NFC"
  }
}

# 多个方法使用Sequence
{
  "normalizer": {
    "type": "Sequence",
    "normalizers": [
      { "type": "NFD" },
      { "type": "Lowercase" },
      {
        "type": "Replace",
        "pattern": { "Regex": "\\s+" },
        "content": " "
      }
    ]
  }
}
```

NFD, NFC, NFKD, NFKC这四种方法属于一个类别，叫做Unicode规范化，这里介绍一下。其中规范等价是指的同一个Unicode字符有不同的编码或者组合方式，比如重音符号等。é是一个字符，它的编码为U+00E9；但它也可以表示为两个字符：e的U+0065和◌́ U+0301，即字母和符号分开。这两种就是规范等价形式。NFD规范等价分解就是将所有这种字符都分解成多个字符组合的形式。NFC规范等价组合则是先进行规范等价分解，再组合成单个字符。

兼容等价指的是同一个字符的全角半角形式；数字上标下标和对应的数字形式（2和²）；连字和分开形式（ﬁ和fi）数字和圆圈数字形式（①和1）等等。NFKD兼容等价分解是将这些字符转换为等价的兼容形式，同时也做规范分解。NFKC兼容等价组合则是同时做兼容等价分解+NFC规范等价组合。兼容等价没有“组合形式”。

很多规范化方法都会影响文案的语义，例如转换大小写可能将商标专有名词改掉；数字上标转换为正常数字可能会改掉数值，例如5²修改成52，含义完全不同等等。因此大部分大模型都会尽量减少规范化的方法，希望保持文案语义。像Qwen3就只使用了NFC作为规范化方法，只是合并了Unicode规范等价的字符，这样完全不影响语义，且节约了处理的字符串长度和token数量。

### 预切分
预切分对应tokenizer.json中的pre_tokenizer配置项。它的输入为整个文案字符串，输出为切分后的小片段字符串序列，这就是预切分的作用。后续分词算法会以小片段字符串作为分词的文案，分词器并不会跨字符串分词。

pre_tokenizer的配置形式和normalizer类似，可以传入一个dict，其中type表示方法名，其它是对应方法的参数。也可以使用Sequence对多个预切分方法串联组合使用，只不过方法序列的属性名改成了pretokenizers。还有post_processor和decoder等等，也是类似的配置形式，后面不再赘述了。

虽然配置形式一致，但方法却不一样，不同的分词算法会采用不同的预切分方法。Qwen3使用Byte-Level BPE算法分词，因此这里使用了两个方法：Split负责预切分整个文案，ByteLevel负责转换成字节形式。这里我们重点介绍Split；ByteLevel等介绍Byte-Level BPE算法时再讲。Split方法有这些属性：

* pattern 切分模式，有字符串和正则两种
* behavior 匹配到的分隔符如何处理，有几种取值：Removed/Isolated/MergedWithPrevious/MergedWithNext/Contiguous
* invert 为true时反转，behavior值为部分场景时有效

```python
# 字符串用法
{
  "pattern": {
    "String": "123"
  },
}
# 正则表达式用法
{
  "pattern": {
    "Regex": "[0-9]+"
  },
}
```

不管是字符串，还是正则表达式，配置的都是切分的分隔符，会对整个输入字符串进行多次查找和切分。第一次查找从头开始，第二次查找从第一次查找切分的末尾继续查找，一直到整个输入字符串查找完成。正则表达式也是整个匹配，(xx)这种括号形式的正则分组是不会被预切分处理的。

这里我们以一个字符串"ab#cd##e"为例，展示不同behavior的匹配效果。这里给出配置示例和不同配置项的结果：

```python
{
  "pattern": {
    "String": "#"
  },
  behavior: 'Isolated',
  invert: False
}
```

| behavior取值 | 说明 | 切分结果 |
| - | - | - |
| Isolated | 保留分隔符 | "ab","#","cd","#","#","e" |
| Removed | 丢弃分隔符 | "ab","cd","e" |
| MergedWithPrevious | 将分隔符加到前一个片段末尾 | "ab#","cd#","#","e" |
| MergedWithNext | 将分隔符加到后一个片段开头 | "ab","#cd","#","#e" |
| Contiguous | 将连续的分隔符合并为一个片段 | "ab","#","cd","##","e" |

通过例子可以看到，behavior取值就是对于查找到的分隔符如何处理的约定。invert则是反转behavior的配置。例如behavior取值为Removed丢弃分隔符，加上invert为true时就是保留分隔符，丢弃分隔出来的片段。invert为true时的匹配效果如下：

| behavior取值 | invert为true时说明 | 切分结果 |
| - | - | - |
| Isolated | invert值无作用 | "ab","#","cd","#","#","e" |
| Removed | 保留分隔符，丢弃分隔出来的片段 | "#","#","#" |
| MergedWithPrevious | 相当于MergedWithNext | "ab","#cd","#","#e" |
| MergedWithNext | 相当于MergedWithPrevious | "ab#","cd#","#","e" |
| Contiguous | invert值无作用 | "ab","#","cd","##","e" |

### Qwen3的预切分正则
Qwen3使用的预切分Split方法包含一个大正则字符串，我们分析一下，这个字符串究竟在做什么。首先给出Split方法配置：

```python
{
  "type": "Split",
  "pattern": {
    "Regex": "(?i:'s|'t|'re|'ve|'m|'ll|'d)|[^\\r\\n\\p{L}\\p{N}]?\\p{L}+|\\p{N}| ?[^\\s\\p{L}\\p{N}]+[\\r\\n]*|\\s*[\\r\\n]+|\\s+(?!\\S)|\\s+"
  },
  "behavior": "Isolated",
  "invert": false
}
```

这个正则字符串，是被|分隔成了7个部分，按照短路求值的规则分别进行尝试匹配，如果前一个匹配成功就结束本次匹配，如果不成功则尝试下一个部分。这里分别介绍一下7个部分：

`(?i:'s|'t|'re|'ve|'m|'ll|'d)`。其中`(?i`表示大小写不敏感。这一部分匹配英语中以'为i开头的缩写，例如I'm，dont't等。'm和't这种缩写会被单独切到一个片段中。

`[^\r\n\p{L}\p{N}]?\p{L}+|\p{N}`。其中`\p{L}`表示匹配Unicode字母（英文字母，扩展字母，中文等都算Unicode字母）；`\p{N}`表示匹配单个Unicode数字（阿拉伯数字1，罗马数字Ⅸ和①和²这种都算）。这里的含义为匹配连续的多个Unicode字母，而且最前面允许带一个标点符号字符（非换行符/字母/数字）。例如" hello", ",world"等。这里空格符或逗号和字母被包含在一个片段中了。

`\p{N}`且分出单个数字字符。例如这里有数字12345，会被切分为5个片段："1","2","3","4","5"。

` ?[^\s\p{L}\p{N}]+[\r\n]*`。`\s`表示匹配任意一个空白符。注意这里首先以一个空格问号开头，表示允许最前面是一个空格。然后允许一个或多个标点符号，最后允许任意的换行符。举例：	"!!!", "。\n", " !!!\r\n\r\n"等。

`\s*[\r\n]+`。任意的空白符，后跟多个换行符。例如"  \n", "\t\r\n\r\n"等。

`\s+(?!\S)`。`\S`表示匹配任意一个非空白符。`(?!xxx)`表示零宽度负预测先行断言，表示此位置的后面不能匹配xxx。这段的直接含义为匹配多个空白符，但后面不能跟空白符，那就是说后面还要跟一个空白符。意思为匹配多个连续出现的空白符的非最后一个。因为最后一个留给正则首个部分了。例如"ab\t\t\tc"会被切分为"ab","\t\t","\tc"。

`\s+`匹配任意的非空白符，作为空白符号的兜底使用。

了解完这个正则后，我们有个疑问：为什么要用这种正则预切分文本呢？这样做有什么优势呢？事实上，这个正则来源于OpenAI开源的tiktoken库，这个库是OpenAI自己模型使用的分词包，包含词表/分词器/预切分方法等相关工具。Qwen3的这个正则，就是对cl100k_base使用的正则进行了微调。

BPE是基于相邻字符的出现频次进行分词的算法。如果我们将整个文本直接提供给分词器分词，那么必然分出一些跨越单词/句子甚至段落的无意义token，例如将"hello world"中的"o w"作为一个token；将"你好，今天天气如何？\n你好！"中的"何？\n你"作为一个token，如果出现大量这种token会对模型理解语言造成损害。对于数字层面，如果不限制单个数字作为token，那么会出现大量的数字组合token，例如2026，1314等等，这样会增加词表总数，同时单个数字切分token也方便模型学习理解数值和计算规律。至于单个空白和单词切分在一起，是因为这种场景大量出现，且这样合并节约token，如果不做这种限制，就会出现同一个单词且分出很多token的现象，例如"hello","hello,","\nhello","\nhello\n"，这样也会增加词表总数，也就压缩了非常见但是重要的词在词表中单独token表示的空间。

总之，这套正则是大模型发展中逐渐演化而来的，是人类手工设计的先验规则，经过工程实践证明对于后续的分词器和模型理解语言是有帮助的。（先验表示模型训练前，事先给出的规则/约定等）

## 字符级BPE
Qwen3的分词算法是Byte-Level BPE，即字节级别BPE算法。但为了方便理解，我们先描述字符级别的BPE算法，即在Unicode字符级别处理，不拆分为字节。

### BPE介绍
BPE的全称为（Byte Pair Encoding），中文叫做“字节对编码”，最初被发明是作为一个数据压缩技术被使用的。后来被引入自然语言处理NLP任务，作为一种分词算法使用。我们注意到BPE的名称中有“Byte”字节的描述，这是因为数据压缩BPE算法是以字节为单位进行处理的，因此算法名称中带“字节”。但被引入NLP时，首先是以字符作为单位处理的，因此普通的BPE分词算法被称为字符机分词算法。后来GPT-2使用将字符拆分为字节再使用BPE算法分词，因此叫做Byte-Level BPE，即字节级别BPE算法。


### 词表生成

### 使用词表分词

### byte fallback

## Byte-level BPE

## 总结

## 参考
- 【AI】一文读懂大模型生态：分类/参数/结构/训练/GPU/评测/排行/社区\
  https://jzplp.github.io/2026/llm-stru.html
- ASCII 百度百科\
  https://baike.baidu.com/item/ASCII/309296
- ISO-8859-1 百度百科\
  https://baike.baidu.com/item/ISO-8859-1/7878872
- 梦开始的地方————C语言\
  https://blog.csdn.net/daghuidgwa/article/details/146296032
- 程序员必备：彻底弄懂常见的7种中文字符编码\
  https://zhuanlan.zhihu.com/p/46216008
- 统一码 百度百科\
  https://baike.baidu.com/item/统一码/2985798
- UTF-8 百度百科\
  https://baike.baidu.com/item/UTF-8/481798
- UTF-16 百度百科\
  https://baike.baidu.com/item/UTF-16/9032026
- UTF-32 百度百科\
  https://baike.baidu.com/item/UTF-32/734460
- Unicode 和 UTF-8 有什么区别？\
  https://www.zhihu.com/question/23374078/answer/2110366004899534665
- Unicode 和 UTF8，究竟哪个是「字符集」？
  https://www.zhihu.com/question/443647662/answer/1726059908
- Jinja 文档\
  https://jinja.palletsprojects.com/
- Jinja GitHub\
  https://github.com/pallets/jinja
- tiktoken GitHub\
  https://github.com/openai/tiktoken
- TikToken 使用教程：从原理到实战，一文搞懂 OpenAI 的文本分词利器\
  https://zhuanlan.zhihu.com/p/2020961744743317969
- 字节对编码 百度百科\
  https://baike.baidu.com/item/字节对编码/3835001

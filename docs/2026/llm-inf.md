# 【AI】大模型推理时屏蔽token的场景与算法：EOS、字典树、n-gram、KMP、AC自动机

## 置-inf和单token处理
大模型推理时，深度神经网络输出的logits值经过一系列处理后，从中选择一个作为值，它所对应的向量下标，就是输出的tokenid。但因为各种原因，可能是违禁词，可能是品牌名，可能是输出长度控制，可能是特殊的结构化数据等，这些原因导致模型需要禁止当前输出某些token。最常见的方法就是“置-inf”，即拿到logits之后，将我们不希望输出的tokenId对应的logit值设置为-inf。

由于e^{-inf} = 0，因此后面的softmax函数中，无论其它logit的值是多少，被置为-inf的logit值概率必定为0，因此实际上它就被排除在候选token之外。通过这种方式，可以让模型避免输出对应的token，实现屏蔽的效果。

在不同方法的作用下，置inf可以实现不同的应用效果。首先我们来看一下最简单的方法，即“单token处理”。具体操作为：

1. 预先准备好一个屏蔽token表，例如 [你好, 苹果, 安卓]
2. 对照大模型token词表，找出对应的tokenId，整理成id表 [123, 545, 45768]
3. 大模型推理时，输出的logits先过一遍id表，下标满足对应的id，logit值就置为-inf

其中前两步可以提前做好，大模型直接引用id表，并不需要每次大模型推理时才查一遍。

这种方式非常简单，一般用在屏蔽模型特殊功能token，单个token就可以处理的禁止词，品牌版权词，合规性等等。例如需要屏蔽模型特殊功能token可能有 <|im_start|> 消息起始标记，<|endoftext|> 序列填充值等等。但大部分禁止词都是包含多个token的，不能单纯使用token表处理，我们将在后面介绍处理方法。

## EOS控制
### EOS标记
EOS的全称是End-of-Sequence，中文名为“序列结束”，指的是大模型中表示一段文本结束的标记。不同模型的EOS标记不同，这里列举下Qwen3的EOS标记：

| tokenId | 对应文本 | EOS级别 |
| - | - | - |
| 151643 | <\|endoftext\|> | 文档级EOS |
| 151645 | <\|im_end\|> | 对话级EOS |

Qwen3的EOS标记有两种，其中文档级EOS主要是训练时使用的。训练时模型会接收大量的文档，其中每个文档最后被加上文档级EOS标记，表示当前文档结束，后面的新文档内容和EOS之前的文档内容无关。

对话级EOS则是对多轮对话中的问题和答案结束进行标记，大模型用它来标识当前的用户提问和模型回答是否结束。这些特殊标记只在模型内部使用，在给用户展示前会过滤处理，因此我们使用时看不到这些标记。Qwen3的对话模板的简化版是这个样子：

```
<|im_start|>system
你是AI助手，帮助用户解决问题<|im_end|>
<|im_start|>user
你好<|im_end|>
<|im_start|>assistant
你好！有什么可以帮你的？<|im_end|>
<|im_start|>user
今天天气怎么样<|im_end|>
<|im_start|>assistant
今天天气晴朗，气温较热。<|im_end|>
<|im_start|>user
谢谢<|im_end|>
<|im_start|>assistant
不客气！<|im_end|>
```

其中system表示给AI的“系统提示”，一般表示AI的身份和作用；user表示用户的提问；assistant表示AI的回答。可以看到提问和回答后面都有<|im_end|>，这就是对话级EOS。我们与AI的对话，就是先被转换成这种文本格式，然后再传给大模型进行推理的；模型给出的回答也是这种格式，需要工具解析才能拿到回答文本。这种工具叫tokenizer，中文一般称作分词器。

### 模型输出EOS
用户输入问题，模型进行回答时，模型应该如何控制自己的输出是否结束呢？就是使用EOS。确切的说，是模型自身输出EOS这个token，表示自己已经回答完毕了。推理引擎看到EOS标记，便不再继续让模型生成token，而是把回答返回给用户。

虽然在多轮对话中，我们主要使用对话级EOS，但实际应用时，两个EOS标记都可以作为结束标记使用。假设模型在回答中输出了文档级EOS，推理引擎也会认为模型回答结束。推理引擎是支持配置生效的EOS标记的，Qwen3模型的配置在generation_config.json中的eos_token_id属性，通过文件内容可以看到就是配置了前面两个EOS的tokenId。

可以看到对话模板中实际上不只有EOS这一个特殊标记，实际上特殊标记有好多种，而且都不是提供给用户看的。分词器负责对话模板拼合与对话数据之间的转换，我们在[【AI】大模型本地部署与量化：Ollama、transformers、llama.cpp实践](https://jzplp.github.io/2026/llm-deploy.html)文章中，本地启用大模型进行推理时，就做过这种转换，这里我们再将转换代码列出：

```python
# 对话历史列表
messages = [
    {"role": "system", "content": "你是AI助手，帮助用户解决问题"},
    {"role": "user", "content": "你好"},
    {"role": "assistant", "content": "你好！有什么可以帮你的？"},
    {"role": "user", "content": "今天天气怎么样"},
    {"role": "assistant", "content": "今天天气晴朗，气温较热。"},
]
while True:
    # 用户输入问题
    user_input = input("\n你：")
    # 把用户问题加入历史对话中
    messages.append({"role": "user", "content": user_input})
    # 将历史对话按 Qwen3 模板转为文本
    # tokenize=False 把 messages 渲染成文本字符串，不转成 token id
    # add_generation_prompt=True 在末尾自动补上 <|im_start|>assistant\n
    text = tokenizer.apply_chat_template(
        messages, tokenize=False, add_generation_prompt=True,
    )
    # 将文本编码为输入TokenId的列表
    # return_tensors="pt" 生成 PyTorch tensor 格式数据
    model_inputs = tokenizer(text, return_tensors="pt")
    # 模型推理生成回答
    outputs = model.generate(**model_inputs, max_new_tokens=512)
    # 解码出新增部分（去掉输入部分），跳过特殊 token
    response = tokenizer.decode(
        outputs[0][len(model_inputs["input_ids"][0]):], skip_special_tokens=True
    )
    # 把模型回复加入历史，用于下一轮对话的上下文
    messages.append({"role": "assistant", "content": response})
```

通过代码可知，我们保存的对话数据并不是对话模板提供的数据，而是一个包含一条一条问答的list，其中并没有任何特殊标记。tokenizer.apply_chat_template方法将list套入对话模板生成文本格式的数据，再转换为tokenId列表提供给大模型。tokenizer.decode接收模型输出的tokenId列表，转换为文本。前面代码中我们控制只解析了模型输出部分，且跳过了特殊标记token。

通过前面代码也可以看出，虽然特殊标记不能跨模型使用，但经过分词器处理后，我们拿到的对话数据messages不包含任何一个特殊标记，这份数据是完全可以提供给其它模型进行处理和回答。

因此我们也获得了跨模型对话的能力，即A模型的对话历史给B模型，B模型也可以正常读取对话历史并继续回答。例如OpenCode等Agent提供了对话中切换模型的能力，同一个上下文可随时切换模型回答。不过这时候系统提示依然是“对话中第一个模型”的，因此新模型可能并不知道自己是被“切换”后才来回答的，甚至可能将自己误认为是第一个模型。

### 输出长度控制
在大模型推理时，经常开启输出token的长度控制，防止模型过早停止或者一直不停的输出。一般有最大长度和最小长度两种控制，实现都非常简单。例如前面的推理代码中，就包含了max_new_tokens这个最大输出长度控制。

首先描述输出最小长度控制，流程为：每次输出时判断当前输出token序列长度，如果大于最小长度，则不做处理。如果小于最小长度，则将EOS这个token对应的logit值设置为-inf，使其输出的概率为0，无法被选中。使用python形式的伪代码流程如下：

```python
# EOS的tokenId
EOS_IDS = [151643, 151645]
# 最小长度
MIN_LENGTHS = 512
# 输出token序列
output_token = []

while True:
  # 生成logits
  logits = gen_logits()
  # 如果小于最小长度
  if len(output_token) < MIN_LENGTHS:
    # EOS对应的logit赋值-inf
    logits[EOS_IDS] = -torch.inf
  # 获取tokenId
  token_id = get_token(logits)
  # 模型输出EOS，终止输出
  if token_id in EOS_IDS:
    break
  # 放入输出序列
  output_token.append(token_id)
```

然后再说最大长度控制。这个就更简单了，到长度了直接截断，不再继续生成即可。这是大部分推理引擎的做法。伪代码形式如下：

```python
# EOS的tokenId
EOS_IDS = [151643, 151645]
# 最大长度
MAX_LENGTHS = 512
# 输出token序列
output_token = []

while True:
  # 生成logits
  logits = gen_logits()
  # 获取tokenId
  token_id = get_token(logits)
  # 模型输出EOS，终止输出
  if token_id in EOS_IDS:
    break
  # 放入输出序列
  output_token.append(token_id)
  # 如果等于最大长度，便不再继续输出
  if len(output_token) >= MAX_LENGTHS:
    break
```

transformers还支持另外一种截断方式，它并不是到了长度截断，而是在MAX_LENGTHS - 1长度的时候，模型正常输出logits。然后将其中表示非EOS标记的值都置为-inf，EOS标记对应的logit值设置为0。经过softmax函数时，非EOS标记的概率为0，EOS标记的概率为非0。这样模型最后一个输出token必然是EOS标记，也就是实现了终止输出的效果。伪代码形式如下：

```python
# EOS的tokenId
EOS_IDS = [151643, 151645]
# 最大长度
MAX_LENGTHS = 512
# 输出token序列
output_token = []

while True:
  # 生成logits
  logits = gen_logits()
  # 当前距离最大长度为1
  if len(output_token) + 1 >= MAX_LENGTHS:
    # logits全部值设置为-inf
    logits[:] = -torch.inf
    # EOS对应的logit赋值0
    logits[EOS_IDS] = 0
  # 获取tokenId
  token_id = get_token(logits)
  # 模型输出EOS，终止输出
  if token_id in EOS_IDS:
    break
  # 放入输出序列
  output_token.append(token_id)
```

这种方式实际上让模型多做了一次没用的前向计算。虽然在实际大规模推理场景中，都是一批batch并行处理的，多算一步也不会怎么浪费性能，但看起来确实有点奇怪。在大模型时代之前，模型参数量和硬件要求没这么大，多算一步也无所谓。但现在基本所有模型都不会使用这种方式，即使在transformers中也是默认关闭的。

另外transformers不一样的一点是，transformers中的max_length配置指的是输入问题（+对话上下文）和回答一起的总长度，而其它推理引擎使用的max_tokens配置一般都指的是纯输出长度。transformers如果希望指定纯输出长度，需要使用max_new_tokens配置。

## no-repeat-ngram
### 禁止重复n-gram
no-repeat-ngram的含义是禁止重复n-gram，n-gram表示长度为n的序列，可以是词，也可以是字母，在大模型场景中指的就是token，即长度为n的token序列不允许出现重复。它是绝对“不允许出现”，但不管是代码，还是创意文本，都存在重复但是需要输出的场景，因此no-repeat-ngram方法在大模型时代已经基本不被采用了。但它的实现比较简单，思路有可借鉴之处，也切合本文主题（置-inf），因此我们还是学习一下它的方法。

首先提前设置一个常数n，表示禁止重复的序列长度。在实际使用中一般取值3或4。6以上的值一般较难触发，意义不大。依然是在大模型推理时，每次新生成logits值之后处理：

1. 取模型最后生成的，长度为n-1的token子序列，这个子序列起名叫前缀。
2. 在模型生成的序列中，查找是否存在与前缀序列相同的子token序列（除了最后的那个，那就是前缀序列自己）。
3. 如果能找到，则将重复的子token序列的后面一个token记录下来，最后形成一张token表。
4. 将这个token表中对应token的logit值设置为-inf，使其无法被选中，最后也就无法生成长度为n的重复token序列。

下面以n=3和一个实际的输出序列为例，画出了no-repeat-ngram的处理方法流程：

​![](/2026/llm-inf-1.png)

可以看到，方法确实非常简单，实际的效果就是“根本不允许长度为n的重复子串出现”。这种硬性屏蔽太过严厉，并不符合应用场景要求。因此模型一般使用之前介绍过的惩罚项来优化模型输出重复内容的问题。惩罚项虽然也降低模型输出重复内容的概率，但并不会完全禁止，是“软性惩罚”，在应用中比no-repeat-ngram要更合理。

### 下标匹配法
no-repeat-ngram方法实际应该怎么求解呢？首先我想到的方法就是，每次生成token时，从输出序列头开始，一个子串一个子串的向后匹配，注意匹配时是在原串上进行遍历，无需创建新子串。设输出序列长度为L，生成token次数为M，no-repeat-ngram方法的n值为N。伪代码如下：

```python
N = 4
# 输出token序列
output_token_ids = []

# 单次输出token时，no-repeat-ngram方法的处理函数
def no_repeat_ngram(logits):
  L = len(output_token_ids)
  # 输出序列长度小于N时不处理
  if L < N: return
  # 前缀序列起始下标
  prefixIndex = L - N + 1
  # 遍历每个子串
  for i in range(L - N + 1):
    flag = False
    # 判断子串的前N-1个元素是否与前缀序列匹配
    for j in range(N - 1):
      if output_token_ids[prefixIndex + j] != output_token_ids[i + j]:
        flag = True
        break
    # 不匹配
    if flag: continue
    # 匹配则对应的logit值设置为-inf
    logits[output_token_ids[i + N - 1]] = -torch.inf

while True:
  # 生成logits
  logits = gen_logits()
  # 禁止重复n-gram
  no_repeat_ngram(logits)
  # 获取tokenId
  token_id = get_token(logits)
  # 放入输出序列
  output_token_ids.append(token_id)
  # 符合条件则终止输出token
  if isEnd(output_token_ids): break
```

方法的关键是使用了一个二层循环，用下标判断子串是否匹配，使用这种方法，可以不用创建任何数组，空间占用非常高效。不考虑输入数据本身的空间时（即使不开启本方法也要占用空间，因此不考虑这部分），对应时间和空间复杂度为：

* 时间复杂度 平均 O(M·L) 最坏 O(M·L·N)
* 时间复杂度 N看作常数 O(M·L)
* 空间复杂度 O(1)

由于no-repeat-ngram方法本身就是为了避免重复出现而设置的，因此最坏情况不会出现，绝大部分场景在第一个第二个就不匹配了。因此平均场景下时间复杂度不用考虑N。再者N的值通常很小，不会设置6以上的值，因此N可以看作常数。

注意观察上面的代码，我们发现这个任务实际上就是子串匹配任务，这个任务是有很多复杂度优化算法的，例如上学时学过的KMP方法等。这些优化算法可以将较坏场景下单个token生成时的时间复杂度从 O(L·N) 降低为 O(L+N)。我们以KMP算法为例，列举一下复杂度：

* 时间复杂度 平均 O(M·L) 最坏 O(M*(L+N))
* 时间复杂度 N看作常数 O(M·L)
* 空间复杂度 O(N)
* 空间复杂度 N看作常数 O(1)

部分场景确实有优化，但由于N较小，而且大多数情况下不会触发重复，再加上no-repeat-ngram方法本身就避免了最坏场景，因此这些优化算法的效果有限，部分场景甚至会导致性能下降。实际推理引擎也没有采用这些子串匹配优化算法来处理。

### 切片比较法
虽然下标匹配法不使用额外空间，时间复杂度也不高，但大部分推理引擎在类似的场景下却没有使用下标匹配法处理，而是将序列切片并直接使用相等符号判断。切片相当于创建一个新子串，会带来额外的时间和空间消耗，按道理应该比下标匹配法劣化才对，为什么大家都在用呢？我们写一个测试代码比较一下。

```python
import timeit

# 单纯range并不存元素，要创建list
list1 = list(range(1, 1000))
list2 = list(range(101, 106))
start = 100

# 下标匹配法
def fun1():
  for i in range(5):
    if list1[i + start] != list2[i]:
      return False
  return True

# 切片比较法
def fun2():
  return list1[start:start+5] == list2

# 所有元素值相等
print("下标匹配法 最坏场景", timeit.timeit(fun1, number=100000))
print("切片比较法 最坏场景", timeit.timeit(fun2, number=100000))
start = 200 # 第一个位置就不匹配
print("下标匹配法 最好场景", timeit.timeit(fun1, number=100000))
print("切片比较法 最好场景", timeit.timeit(fun2, number=100000))
```

timeit方法会将函数执行number次数，统计花费的总时间。按照我们前面的想法，应该是下标匹配法全面好于切片比较法才对，但实际结果却相反。

```
下标匹配法 最坏场景 0.021343400003388524
切片比较法 最坏场景 0.006935399957001209
下标匹配法 最好场景 0.00893529993481934
切片比较法 最好场景 0.0070195000153034925
```

可以看到，下标匹配法全面劣化于切片比较法。这是为什么呢？Python是一个解释型语言，背后有一个解释器，一般是CPython，因此Python语句可以理解为是被一句一句解释为预先编译好的C语言处理逻辑（例如函数）执行的。C语言贴近机器，执行效率很高，但Python由于多了一层解释器，而且里面封装了一些额外逻辑，因此多句Python语句的效率是不如用尽量少的语句，将任务交给Python本身就有的方法来执行效率更高。例如切片比较法只有一句，两个操作（切片和比较）；下标匹配法则有大量Python操作，因此效率低一些。

切片法虽然创建了一个新数组，但实际上创建的是一个指针数组，是一次分配了大内存再逐个赋值指针。由于内部直接调用C语言逻辑，因此比我们用Python先解释再执行效率高得多，毕竟解释器本身也是有成本的。如果这两段代码直接用C语言写，那下标匹配法可能确实要更快。另外，序列的==直接比较，内部和我们自己实现的方法基本一致，但也由于是封装的C语言逻辑，所以更快。因此虽然切片比较法创建了额外空间，但时间效率不一定比下标匹配法更低。

注意在不同电脑上的执行结果不同，例如部分电脑在最好场景下，下标匹配法可能也会比切片比较法稍快一点，但两者相差不大。下面我再给出用切片比较法实现的no-repeat-ngram伪代码：

```python
N = 4
# 输出token序列
output_token_ids = []

# 单次输出token时，no-repeat-ngram方法的处理函数
def no_repeat_ngram(logits):
  L = len(output_token_ids)
  # 输出序列长度小于N时不处理
  if L < N: return
  # 前缀序列
  prefix = output_token_ids[L - N + 1:]
  # 遍历每个子串
  for i in range(L - N + 1):
    # 判断子串是否与前缀序列匹配
    if output_token_ids[i:i + N - 1] == prefix:
      # 匹配则对应的logit值设置为-inf
      logits[output_token_ids[i + N - 1]] = -torch.inf

while True:
  # 生成logits
  logits = gen_logits()
  # 禁止重复n-gram
  no_repeat_ngram(logits)
  # 获取tokenId
  token_id = get_token(logits)
  # 放入输出序列
  output_token_ids.append(token_id)
  # 符合条件则终止输出token
  if isEnd(output_token_ids): break
```

这种方法创建子串比较后丢弃，因此时间和空间复杂度上看起来更高。但注意因为使用后丢弃，所以空间也并没有耗费太大。当N看作常数时，复杂度与前面方法差距不大。

* 时间复杂度 O(M·L·N)
* 时间复杂度 N看作常数 O(M·L)
* 空间复杂度 O(N)
* 空间复杂度 N看作常数 O(1)

### 增量索引+hash法
观察前面切片比较法的代码，发现每次创建的都是重复的子串，每来一个新token，只有最后一个子串是真正新构建的。那能不能每步把创建的子串存下来，这样就无需重复创建了。同时子串的最后一个值有特殊作用，因此可以用一个key:value结构来保存，key为子串，value为包含同key的最后一个值的序列，我们用set避免多次存储相同值。这样的话还免去了每个子串比较的循环，直接用一次查找即可。我们直接看伪代码：

```python
from collections import defaultdict

N = 4
# 输出token序列
output_token_ids = []
# 创建一个value为set的自动初始化的dict
mp = defaultdict(set)

# 单次输出token时，no-repeat-ngram方法的处理函数
def no_repeat_ngram(logits):
  L = len(output_token_ids)
  # 输出序列长度小于N时不处理
  if L < N: return
  # 前缀序列起始下标
  prefix = tuple(output_token_ids[L - N + 1:])
  # 添加最后一个子串到dict中
  mp[tuple(output_token_ids[L - N: -1])].add(output_token_ids[-1])
  # 用前缀在dict中匹配
  if not mp.get(prefix): return
  # 找到则设置每个值对应的logit为-inf
  for idnum in mp[prefix]:
    logits[idnum] = -torch.inf

while True:
  # 生成logits
  logits = gen_logits()
  # 禁止重复n-gram
  no_repeat_ngram(logits)
  # 获取tokenId
  token_id = get_token(logits)
  # 放入输出序列
  output_token_ids.append(token_id)
  # 符合条件则终止输出token
  if isEnd(output_token_ids): break
```

key:value结构我们使用dict，它的查找和赋值时间复杂度都使用hash方法，时间复杂度为O(1)。但list不能作为dict的key，因此要先转成tuple，相当于不允许变化的数组，再作为key。dict的value是set，第一次赋值需要初始化，这里直接使用defaultdict，当读取时自动执行初始化操作，使代码更简单。对应的时间和空间复杂度如下：

* 时间复杂度 O(M·N)
* 时间复杂度 N看作常数 O(M)
* 空间复杂度 O(N*M)
* 空间复杂度 N看作常数 O(M)

可以看到，这个时间复杂度是这些方法中最快的，这得益于增量构建和hash方法，免去了每次生成子串和比较的消耗。但空间复杂度是最高的，因为需要存储所有历史生成的子串，因此是一个空间换时间的算法，但由于N一般较小，因此空间占用也不会很大。

但实际上，很少有推理引擎会用这种方法解决问题。因为前面的方法都是“无状态”的，即不管什么阶段，哪怕之前已经生成了很多token，中间才开启这个方法，也能正常使用。但增量索引+hash方法需要维护一个子串的dict，就要从生成token开始维护这个状态。有状态相比无状态在引擎设计上要复杂很多，毕竟无法开箱即用。因此推理引擎倾向于只将重要且非常耗时的状态额外维护，例如KV Cache。no-repeat-ngram方法并不流行，且每次重建也不太耗时，因此这种“不重要”的方法，就基本不会被维护进推理引擎中，而是依然使用切片比较法实现。

## 禁用词
### 问题描述和切片hash法
为了合规，防止侵权等场景，大模型输出时要禁用一些词（字符串），这些字符串转换为token之后，长短不一。如果是单个token的场景，那可以参考前面单token的处理方式直接设对应logit值为-inf。但如果转换后是一个token序列呢？这一部分就是来研究多个不等长的token序列在大模型推理时禁止出现的问题。

我最先想到的方法就是，在大模型每次生成token时，枚举这些禁用token序列，其中最后一个token为后缀单独摘出。然后这些序列和等长的大模型输出token序列尾部进行比较，如果相等则设置单独摘出的那个token对应的logit值为-inf。

这个流程是不是和no-repeat-ngram有点像？是的它和no-repeat-ngram的做法比较接近，区别在于：不需要用历史输出构建禁用表；再加上禁用表的长度不是固定的。因此也可以参考no-repeat-ngram的优化方法，使用提前索引+hash方法实现。我们首先看伪代码：

```python
from collections import defaultdict

# 预设禁用词tokenId序列表
f_list = [
  [332, 234, 4653],
  [4875, 486, 486, 87698],
  [468, 465, 76],
  [897, 432, 1325, 4684, 768, 46835],
  # ...
]
# 创建一个value为set的自动初始化的dict
# 数据示例 { tuple([332, 234]): 4653, tuple([4875, 486, 486]): 87698, ... }
mp = defaultdict(set)
# 禁用词token序列的长度-1表
# 数据示例 [2, 3, 5, ... ]
len_list = []
# 输出token序列
output_token_ids = []

# 初始化处理禁用词token序列表
def init_mp():
  # 全局变量声明，防止后面的赋值修改成局部变量
  global len_list
  # 遍历禁用词序列表
  for li in f_list:
    # key序列本身减去最后一个元素 值为最后一个元素的set
    mp[tuple(li[:-1])].add(li[-1])
    # 添加当前序列长度到list中
    len_list.append(len(li) - 1)
  # 对序列长度list进行去重+升序排序
  len_list = sorted(set(len_list))

# 单次输出token时，禁用词处理函数
def f_fun(logits):
  # 输出token序列长度
  L = len(output_token_ids)
  # 从短到长遍历禁用词序列长度
  for lilen in len_list:
    if L < lilen: return
    # 从输出token序列的尾部切出对应长度的序列
    prefix = tuple(output_token_ids[-lilen:])
    # 用前缀在dict中匹配
    if not mp.get(prefix): continue
    # 找到则设置每个值对应的logit为-inf
    for idnum in mp[prefix]:
      logits[idnum] = -torch.inf

def main():
  init_mp()
  while True:
    # 生成logits
    logits = gen_logits()
    # 禁用词处理
    f_fun(logits)
    # 获取tokenId
    token_id = get_token(logits)
    # 放入输出序列
    output_token_ids.append(token_id)
    # 符合条件则终止输出token
    if isEnd(output_token_ids): break

main()
```

代码分为两部分，首先是禁用词序列处理，将序列处理成了dict的格式，key是序列tuple化的值，后面匹配就可以利用hash特性了。value为序列最后一个值，作用是设置对应的logits值为-inf。注意因为不同的禁用词序列长度各异，我们还整理了序列长度表，并进行了去重和排序。第二部分是每次生成token后进行匹配。由于长度不一，这时候我们根据序列长度表，每次切片出不同的前缀序列，进入dict中进行匹配，这里的流程就和no-repeat-ngram完全一致了。

设输出序列长度为L，生成token次数为M，禁用词序列最大长度为N，序列长度表的长度为K，禁用词个数为D。对应复杂度为：

* 时间复杂度 预处理 O(D·N)
* 时间复杂度 推理时 O(M·K·N)
* 空间复杂度 O(D·N)

一般禁用词的长度最长也就是几十个token，因此“序列长度表的长度”最长也就是几十。O(K·N)最多几百，也就是比较大的常数项。禁用词个数确实可能非常多，但预处理只在初始化时进行，甚至可以提前处理好，推理时直接使用。在推理中会遇到成千上万的用户，有无数次生成token，因此预处理耗费的这些时间在平均分到每次推理时，可以忽略不计。

### 字典树
字典树也叫做前缀树，英文名叫做Trie，它是将禁用词序列按照相同前缀挂在一棵树上。序列前缀相同的词共享相同的祖先结点，从根结点到“isEnd”结点的路径，可以组成一个完整的禁用词。这里画图表示下：

​![](/2026/llm-inf-2.png)

结点上标注isEnd，说明这里是禁用词的结束位置。为什么不直接用叶子结点来判断禁用词结束呢？假设一个序列是另一个序列的前缀，这时候虽然树还没有到叶子结点，但已经被标注了isEnd。在这种情况下，更长的序列其实是无用的。例如：

```python
list1 = ['你', '好', '吗']
list2 = ['你', '好', '吗', '我', '好']
# 对应树结构
# root -> 你 -> 好 -> 吗(isEnd) -> 我 -> 好(isEnd)
```

利用字典树进行匹配也非常简单，我们拿到输出序列，从root开始，一步一步向子结点前进，如果存在子结点可以命中下一个token，那么就前进到子结点；如果不能命中，说明当前序列与禁用词不匹配，即无需禁用。套入到大模型推理场景，每次输出token时，字典树也随时前进，如果选择某个token会导致选中isEnd结点，就把对应的logit值设置为-inf。

但实际场景却比这复杂：即禁用词可能出现在输出序列中任何位置，但是我们的树却必须要有个起点才行，这时候字典树要从哪里作为起点匹配呢？答案是每个位置都作为起点。即输出序列中每个位置都进入一次树的入口，跟随序列前进走完整个树的流程。例如下图演示：

​![](/2026/llm-inf-3.png)

因此，位置3的token最多要经过三遍字典树：位置1字典树的第三层结点；位置2字典树的第二层结点；位置3字典树的第一层结点。因为树的层数并不是无限的，而是正好等于最长的禁用词长度，因此一个位置经过的树次数不会超过最大层数。在推理时，我们维护一个当前结点表，表示不同树在这个位置的进度。每生成一个token，树中的每个结点就进行匹配，存在符合的子结点就前进一次，如果不匹配就在结点表中删除。最后别忘了在结点表中增加一个root结点，表示一个新树进入。

同时在选token之前，我们遍历结点表，当结点表的子结点存在isEnd时，即如果选中了这个子结点的对应token，就会触发禁用词。因此设置这个子结点对应的logit值为-inf。下面来看一下伪代码实现：

```python
# 预设禁用词tokenId序列表
f_list = [
  [332, 234, 4653],
  [4875, 486, 486, 87698],
  [468, 465, 76],
  [897, 432, 1325, 4684, 768, 46835],
  # ...
]
# 输出token序列
output_token_ids = []

# 字典树结点定义
class Node:
  # 构造函数
  def __init__(self):
    # 子结点 key为tokenId，值为Node对象
    self.children = {}
    self.isEnd = False

# 字典树根结点
root = Node()
# 当前禁用词树结点表
node_list = [root]

# 初始化字典树
def init_tree():
  # 遍历禁用词序列表
  for li in f_list:
    # 从根结点开始
    node = root
    # 遍历每个token
    for ti in li:
      # 不在树中就创建新结点
      if ti not in node.children:
        node.children[ti] = Node()
      # 树结点随序列前进
      node = node.children[ti]
    # 禁用词结束，设置标记
    node.isEnd = True

# 单次输出token时，禁用词处理函数
def f_fun(logits):
  # 遍历每个树当前结点
  for node in node_list:
    # 遍历每个子结点
    for ci in node.children:
      # 如果子结点存在isEnd，则对应logit设置-inf
      if node.children[ci].isEnd:
        logits[ci] = -torch.inf

# 根据选中token更新和过滤树结点表
def f_refresh(token_id):
  # 修改全局变量
  global node_list
  # 每生成一次token，就新增一个root
  new_list = [root]  
  # 遍历每个树当前结点
  for node in node_list:
    # 选中结点不是子结点，丢弃
    if token_id not in node.children: continue
    # 子结点加入到新序列中
    new_list.append(node.children[token_id])
  # 新序列作为当前序列
  node_list = new_list

def main():
  # 初始化字典树
  init_tree()
  while True:
    # 生成logits
    logits = gen_logits()
    # 禁用词处理
    f_fun(logits)
    # 获取tokenId
    token_id = get_token(logits)
    # 根据选中token更新和过滤树结点表
    f_refresh(token_id)
    # 放入输出序列
    output_token_ids.append(token_id)
    # 符合条件则终止输出token
    if isEnd(output_token_ids): break

main()
```

可以看到实现代码也并不麻烦。下面来讨论下复杂度问题。设输出序列长度为L，生成token次数为M，禁用词序列最大长度为N，序列长度表的长度为K，禁用词个数为D，树中最大子结点个数为E。每次需要遍历禁用词树结点表*子结点即可，最长也就是N·E。对应复杂度为：

* 时间复杂度 预处理 O(D·N)
* 时间复杂度 推理时 O(M·N·E)
* 空间复杂度 O(D·N)

虽然看起来和切片hash法好像不能直接比较，但N·E系数也不大，好像两种方法差不多？但实际上切片hash法的K·N是固定的，即不管最好情况还是最坏情况都需要做同样的处理。但是字典树的N·E却是最坏的上界，实际上绝大部分是达不到的。因此这个方法平均比切片hash法更快。

但我们注意到一点，字典树是”有状态的”，需要在token生成时一直维护一个变化的树结点表。在no-repeat-ngram方法中我们讲过，除非重要或者消耗资源巨大，否则推理引擎是不愿意维护的。因此部分推理引擎的实现去掉了维护状态，而是每次生成token时，从头开始重新构建树结点表，这样时间复杂度就变高了。

### KMP算法
我们后面要介绍AC自动机，但在此之前先要了解KMP算法，这里介绍一下。KMP算法的全称叫做Knuth-Morris-Pratt算法。名称来自于三个人名，其中Knuth曾经获得过图灵奖。KMP算法是用来解决两个序列串匹配问题的：给定序列S1和S2，判断S1中是否包含S2，并找出位置。我们首先看一张普通方法和KMP算法的查找对比图：

​![](/2026/llm-inf-4.png)

通过图可以看到，使用最简单的方法进行串匹配时，从S1的位置1开始，S1和S2如果相同则两个串都向下走。如果走到某个位置不匹配，则S1从起始点+1，即位置2重新开始；S2则从位置1从头开始。这样会造成某些位置会重复走多次，例如左边S1的位置2和3，实际上各自被匹配了两遍。
尤其是当S2串中有一部分“可复用”的信息时，失配（即匹配失败）后直接从头开始是不必要的。例如右边KMP方法中，模式串位置123和345是相同的模式，如果模式串位置6失败，即345都匹配成功，这时候可以S1位置不动，仅S2串后退到位置4，这样S2串中的位置123依然与S1串前面的3个位置匹配，无需从头开始。事实上使用KMP方法进行匹配时，S1的位置永远不会向后退，相比于普通方法，时间效率高很多。

这些可复用的信息，实际上是子串中的“最长相等前后缀”，我们需要使用一个next数组，来提前统计S2中的这个信息。我们依然先用一张图来介绍next数组。

​![](/2026/llm-inf-5.png)

通过图可以很清楚的看到，我们从1开始，依次对S2不同长度的子串求这个“最长相等前后缀”，这个后缀的最大长度，就是next数组对应位置的值。具体做法是，将这个“后缀子序列”挪到序列得头部，如果所有元素对应位置都一一匹配，就说明这是相等前后缀。注意相等的前后缀并不是回文串，即并不是AB和BA这种尾对尾，头对头的关系，而是AB对应AB这种“后缀的第一个位置对应序列头的第一个位置，后缀的最后一个位置对应前缀的最后一个位置”。这里仅理解next数组中值的含义，具体构建算法会在后面介绍。

有了next数组，就可以真正的进行匹配流程了。当失配时，S1下标i不回退，S2下标j回退到j = next[j-1]的位置，此时S1和S2前面的位置依旧是匹配上的。如果此时i和j还是不匹配，j再按照j = next[j-1]继续回退，直到0。如果最后还是不匹配，则i++，从S1的下一个位置从头开始匹配。这里用流程图表示（注意图中下标以1开头）：

​![](/2026/llm-inf-6.png)

那么如何构建next数组呢？观察next数组的含义与前面的匹配流程，我们发现next数组实际上就是在找“重复的前后缀”，因此可以用与匹配相同的流程实现。即求next[i]时，利用j = next[i-1]的值，即前面i-1长度的子串重复前后缀。到长度为i时，相比于i-1新加了一个尾部值，那么我们将这个新尾部值与next[i-1]这个位置相比较，如果相同则说明这个新值会导致重复前后缀长度+1，即next[i] = j+1。如果不同，那么和正常匹配时一样，我们继续回退找next[j-1]，尝试寻找更短的匹配模式。这里还是用流程图表示（注意图中下标以1开头）：

​![](/2026/llm-inf-7.png)

理解了全部算法过程，现在可以用代码完整实现了，这里使用Python语言编写整个KMP算法（这次并不是伪代码，而是真实的完整实现）：

```python
list1 = [1,2,3,1,2,3,1,3,2]
list2 = [1,2,3,1,3]

def genNext(l2):
    nextl = [0]*len(l2)
    for i in range(1, len(l2)):
        j = nextl[i-1]
        while j >= 0:
            if l2[i] == l2[j]:
                nextl[i] = j + 1
                break
            if j == 0: break
            j = nextl[j-1]
    return nextl

def kmp(l1, l2):
    nextl = genNext(l2)
    j = 0
    for i in range(len(l1)):
        while True:
            if l1[i] == l2[j]:
                j = j + 1
                if j == len(l2): return i-j+1
                break
            if j == 0: break
            j = nextl[j-1]
    return -1

print(kmp(list1, list2))
```

注意Python下标是以0开头的，因此计算上与前面的示意图可能有一点区别。下面我们再来分析一下复杂度。设序列S1和S2的长度分别为N和M，由于使用了next数组，因此额外空间复杂度为O(M)。时间复杂度分为两部分，第一部分是构建next数组：首先S2串循环一遍是O(M)；循环内部虽然有二层循环回退，但注意回退的前提条件是一层循环往前走了多少步，二层循环最多才能退多少步。因此，构建next数组时回退步数最多为M，因此总时间复杂度为O(M)。

时间复杂度的第二部分是匹配过程，首先S1串循环一遍是O(N)，内部第二层循环有回退，但依旧最多回退一层循环的步数。因此匹配的时间复杂度是O(N)。一般情况下，模式串的长度要小于被搜索的串长度（否则也不需要查找了，直接给出找不到即可）。复杂度共计如下：

* 时间复杂度 O(M + N)
* 时间复杂度 N一般大于M O(N)
* 空间复杂度 O(M)

### AC自动机
AC自动机算法的全称为Aho-Corasick Automaton，其中AC表示两个作者名的首字母。自动机来源于计算机科学中的自动机概念，表示一个系统读入序列中的元素，根据预置的规则改变自身状态。这种模式像一个自动运行的机器，因此被称为自动机。

AC自动机是用于解决多个模式串在一个序列串中的匹配问题，即有一个序列S1，和多个模式串，判断S1中是否包含这些模式串。AC自动机结合了字典树与KMP算法的思想，即在字典树上构建了一个类似next数组的“最长相等前后缀”信息，即回退指针。当使用字典树在序列S1上匹配，遇到失配时并不从头开始，而是使用回退指针回退尝试，且S1串的访问永不会退。

对于单模式串匹配来说，分为普通方法和利用“回退指针”的KMP方法，那对于多模式串匹配问题，只使用字典树依然像是“普通方法”，而AC自动机就是多模式串的KMP方法。下面展示字典树+回退指针的效果图：

​![](/2026/llm-inf-8.png)

上图中绿线部分指的是回退指针的指向，可以看到在树的场景下，回退值实际上错综复杂。因为这么多模式串可以互相指向，即模式串A的子串后缀可以是模式串B的前缀，模式串B的后缀又可能是模式串C的前缀，因此回退指针和指向关系非常多。但原理是不变的：即从根结点到当前结点的路径作为子串，如果这个子串的后缀部分正好是某个从根结点的路径的前缀，那么当前结点指向这个最长前缀的尾部结点。

构建回退指针也和KMP方法一样，即看父结点的回退指针的下一级，有没有和当前结点的下一级值一样，如果相同则当前结点的下一级的回退指针就是父结点回退指针对应的下一级。如果不是则拿到回退指针再次进行回退，继续进行比较，直到root终止。事实上单个结点的回退指针可以组成一个链表，链表的起点就是root。

匹配过程也是一样的，序列S1顺着树进行匹配。失配时通过回退指针继续匹配，如果不行则再次回退，最终到root。如果最终没有匹配成功，则序列S1的当前点+1，字典树也从root重新开始。但注意AC自动机在匹配时相比KMP要多一个步骤，我们看下这个场景：

```
模式串1 root -> A -> B -> C -> D -> E
模式串2 root -> B -> C -> D
模式串3 root -> C -> D
```

可以看到，模式串2是模式串1的中间部分，且是完全包含关系。但是这两个串因为起点不一样，所以路径在树中不重合。因此假设我们当前搜索到模式串1的D位置时，实际上模式串2已经被完全匹配了，但是模式串1的D位置却没有isEnd标记，导致树没有认为匹配成功。

但这时候，模式串1的D位置的回退指针，实际上是指向模式串2的D位置的。因此通过回退指针信息，是可以搜索出这种包含场景的。因此为了应对这个场景，我们需要在每次匹配后，都搜索一下当前结点对应回退指针链表，看看有没有哪个回退指针对应的结点上标记了isEnd。如果有则说明这个串被成功查找到了。这样也会导致匹配成功时，实际上可能同时匹配到多个模式串，例如搜到模式串1的D位置时，模式串2和3都被匹配到了。

这里使用Python语言编写整个AC自动机的算法实现。注意构建回退指针的过程需要层序遍历树，即使用BFS方法。如果用DFS深度优先遍历，会导致深入到某个结点时，其它低层结点还没创建，不知道要回退到哪里。

```python
from collections import deque

# 预设模式串表
f_list = [
  [1,2,3,1,3],
  [1,2,3,1,2,3],
  [1,2,1,3],
  [1,2,3,4,5],
  [1,5]
  # ...
]

# 被匹配的串
list1 = [1,2,3,1,2,1,3,2,1,3,2]

# 字典树结点
class Node:
  def __init__(self):
    # 子结点指针
    self.children = {}
    # 结束标记 isEnd值为对应模式串，表示这个模式串结束
    self.isEnd = None
    # 回退指针
    self.fail = None

# 构建字典树
def init_trie(f_list):
  root = Node()
  for fi in f_list:
    node = root
    for f in fi:
      if f not in node.children:
        node.children[f] = Node()
      node = node.children[f]
    node.isEnd = fi
  return root

# 构建回退指针
def init_fail(root):
  # BFS遍历需要的队列
  q = deque()
  # 根结点入队
  q.append(root)
  # 队列不为空则继续遍历
  while q:
    # 队头出队
    node = q.popleft()
    # 遍历每个子结点
    for a in node.children:
      # 先设置所有回退指针都为root
      node.children[a].fail = root
      # 根结点的子结点，回退指针固定为root
      if node is not root:
        # 起始回退指针
        fail = node.fail
        # 顺着回退指针链表依次回退尝试
        while True:
          if a in fail.children:
            # 找到匹配和设置对应回退指针
            node.children[a].fail = fail.children[a]
            break
          # 回退到root则结束
          if fail is root: break
          # 设置下一层回退
          fail = fail.fail
      # BFS 当前子结点加入到队列中
      q.append(node.children[a])

# 查找方法
def search_AC(s1, root):
  # 初始字典树结点位置
  node = root
  # 使用序号遍历，方便输出下标
  for i in range(len(s1)):
    # 循环遍历回退指针，找到匹配值
    while True:
      if s1[i] in node.children:
        # 如果找到匹配，则更新当前结点位置
        node = node.children[s1[i]]
        break
      # 遍历到root则退出，注意root也要参与匹配一次
      if node is root: break
      # 设置下一层回退
      node = node.fail
    # 遍历当前结点和回退指针，查找有无isEnd结点，即匹配成功
    fail = node
    # 当前位置可能匹配到多个模式串，因此用list
    out_list = []
    # 可以到root就结束，因为root本身不会是isEnd
    while fail is not root:
      if fail.isEnd:
        # 当前模式串匹配成功
        out_list.append(fail.isEnd)
      # 设置下一层回退
      fail = fail.fail
    if len(out_list) > 0:
      # 如果成功匹配，则输出尾元素下标和匹配的模式串序列
      return (i, out_list)
  return (-1)

# AC自动机算法入口
def aca(s1, f_list):
  # 构建字典树
  root = init_trie(f_list)
  # 构建回退指针
  init_fail(root)
  # 实际查找并输出结果
  print(search_AC(s1, root))

aca(list1, f_list)
```

代码实现本身并不算特别复杂。注意AC自动机的输出结果和结束条件可以有多种形式，例如是匹配到一个模式串就结束，还是找到串中所有的匹配等。这里为了适配大模型禁用词场景，将结束条件和输出结果这样定义：找到第一个匹配的模式串就停止向下查找，但是要找到以这个位置结束的所有匹配到的模式串。

因为在大模型场景中，token每生成一次，AC自动机也随之前进一步，如果匹配成功则发现了禁用词的“前缀”，此时如果存在多个禁用词前缀，需要将所有的前缀都找到，并将对应后缀token全部禁用。当然如果适配大模型场景，这里的实现代码要随之改动，具体就不列出了。

最后再讨论一下复杂度问题。设被查找的序列长度为L，生成token次数为M，禁用词序列最大长度为N，序列长度表的长度为K，禁用词个数为D，树中最大子结点个数为E。这里空间复杂度依然是O(D·N)。时间复杂度则要分为三部分：构建字典树是O(D·N)；构建回退指针是O(D·N^2)，首先结点数最坏是D·N，对于每个结点，都要按照链表查找回退指针，最坏是N；查找过程首先要随着token生成M次，其中每次都要对照回退链表查找isEnd，最坏场景是N。因此总的复杂度结果是：

* 时间复杂度 预处理：构建树+回退指针 O(D·N^2)
* 时间复杂度 推理时 O(M·N)
* 空间复杂度 O(D·N)

### AC自动机优化
AC自动机在实际使用中还可以进行优化，进一步提升性能。这一节介绍几个简单的优化方式。第一个优化是：【增加isEnd回退链表】。

在前面的算法实现中，匹配时即使找到了回退指针，还是要继续遍历回退指针链表，因为要找到所有带isEnd的结点，如果找到则说明已经匹配到了模式串。但回退指针链表中，只有少部分结点带isEnd标记，因此查询时会浪费时间在重复遍历回退指针链表上。如果可以单独将带isEnd的fail结点表示出来，那么就不用浪费时间回退了。

大部分人使用的做法是在构建回退指针时，同时做一个链表连接所有的isEnd的fail结点指针，这样查询时可以O(1)的时间找到第一个isEnd结点。只需要遍历一遍链表，就可以找到所有匹配到的模式串。我们大模型禁用词任务需要找到所有匹配到的禁用词，因此我们更激进一点，提前遍历好链表，直接把这个结点本身可以匹配成功的模式串指针用一个序列保存起来。当搜索到这个结点时，直接输出这个序列就是完整的禁用词匹配结果，不需要遍历链表。

```python
from collections import deque

# 预设模式串表
f_list = [
  [1,2,3,1,3],
  [1,2,3,1,2,3],
  [1,2,1,3],
  [1,2,3,4,5],
  [1,5]
  # ...
]

# 被匹配的串
list1 = [1,2,3,1,2,1,3,2,1,3,2]

# 字典树结点
class Node:
  def __init__(self):
    self.children = {}
    # end_list 表示到这个结点可以匹配到的模式串表
    self.end_list = []
    self.fail = None

# 构建字典树
def init_trie(f_list):
  root = Node()
  for fi in f_list:
    node = root
    for f in fi:
      if f not in node.children:
        node.children[f] = Node()
      node = node.children[f]
    # 本结点对应的模式串
    node.end_list.append(fi)
  return root

# 构建回退指针
def init_fail(root):
  q = deque()
  q.append(root)
  while q:
    node = q.popleft()
    for a in node.children:
      node.children[a].fail = root
      if node is not root:
        fail = node.fail
        while True:
          if a in fail.children:
            node.children[a].fail = fail.children[a]
            break
          if fail is root: break
          fail = fail.fail
      # 如果fail指针对应的结点有模式串，则本结点也要包含这些模式串
      node.children[a].end_list.extend(node.children[a].fail.end_list)
      q.append(node.children[a])

# 查找方法
def search_AC(s1, root):
  node = root
  for i in range(len(s1)):
    while True:
      if s1[i] in node.children:
        node = node.children[s1[i]]
        break
      if node is root: break
      node = node.fail
    # 直接判断end_list就能知道匹配了哪些模式串
    if len(node.end_list) > 0:
      return (i, node.end_list)
  return (-1, [])

# AC自动机算法入口
def aca(s1, f_list):
  # 构建字典树
  root = init_trie(f_list)
  # 构建回退指针
  init_fail(root)
  # 实际查找并输出结果
  print(search_AC(s1, root))

aca(list1, f_list)
```

可以看到，我们在构建回退指针时，同步将end_list构建好，而且并没有顺着回退指针链表查找，而是直接使用fail指针对应结点的end_list。同时在匹配时去掉了匹配后依然继续遍历回退指针链表的流程，直接输出end_list即可，时间上并没有增加，反而减少了。但对应的，因为每个结点都要存end_list，最坏情况下每个结点都存所有的模式串指针。因此这是一个空间换时间的做法。

设被查找的序列长度为L，生成token次数为M，禁用词序列最大长度为N，序列长度表的长度为K，禁用词个数为D。总的复杂度结果是：

* 时间复杂度 预处理：构建树+回退指针 O(D·N^2)
* 时间复杂度 推理时 O(M·N)
* 空间复杂度 O(N·D^2)

失配时遍历回退指针链表，这对于Python来说是一个比较消耗性能的操作，而且对于计算机CPU来说，由于指针访问对流水线预测，寄存器缓存性能等都有影响。如果可以去掉匹配时遍历指针链表，对于时间复杂度和硬件性能都有提升。有的，这就是【trie图/DFA化，也有叫做goto表】。

虽然名字很多，但核心思想都是一件事情，即匹配时不管遇到什么输入值，对应的回退结点也可以根据输入值确定的。如果我们可以在每个结点中将所有输入值对应的回退结点都列举完，那么匹配时就不需要再去找什么回退指针了，直接O(1)就可以完整回退。不管是大模型还是其它任务，词表一般都是固定可枚举的。这个方案一听就知道是一个空间换时间的做法。

之前children只表示下一层结点。这时候我们将children的含义拓展，不仅包含下一级结点，还包含回退时要回退的结点，匹配时直接从children查找一次即可，而且100%可以找到。这时候Trie就不再是一个树的含义了，变成了一个图状结构，因此也叫做“trie图”。我们直接上代码实现：

```python
from collections import deque

# 预设模式串表，无重复和空串
f_list = [
  [1,2,3,1,3],
  [1,2,3,1,2,3],
  [1,2,1,3],
  [1,2,3,4,5],
  [1,5]
  # ...
]

# 被匹配的串
list1 = [1,2,3,1,2,1,3,2,1,3,2]

# 词表，需保证包含模式串和匹配串所有值
words = [1,2,3,4,5]

# 字典树结点
class Node:
  def __init__(self):
    self.children = {}
    self.end_list = []
    self.fail = None

# 构建字典树
def init_trie(f_list):
  root = Node()
  # root的回退指针还是root
  root.fail = root
  for fi in f_list:
    node = root
    for f in fi:
      if f not in node.children:
        node.children[f] = Node()
      node = node.children[f]
      # 初始化每个结点回退指针都为root
      node.fail = root
    node.end_list.append(fi)
  return root

# 构建trie图
def init_fail(root):
  q = deque()
  q.append(root)
  while q:
    node = q.popleft()
    # 遍历词表
    for a in words:
      # 如果这个词存在子结点
      if a in node.children:
        # 不是root结点（没有这个判断则会出现自己的fail是自己）
        if node is not root:
          # 直接设置fail指针查找一次即可，不用遍历因为肯定会找到
          node.children[a].fail = node.fail.children[a]
          node.children[a].end_list.extend(node.children[a].fail.end_list)
        else:
          # 父结点为root时，fail指针肯定是root
          node.children[a].fail = root
        q.append(node.children[a])
      else:
        # 不存在子结点，则把父结点fail指针对应词的子结点直接赋值
        if node is not root:
          node.children[a] = node.fail.children[a]
        else:
          node.children[a] = root

# 查找方法
def search_AC(s1, root):
  node = root
  for i in range(len(s1)):
    # 查找一次即可，肯定能找到
    node = node.children[s1[i]]
    if len(node.end_list) > 0:
      return (i, node.end_list)
  return (-1, [])

# AC自动机算法入口
def aca(s1, f_list):
  # 构建字典树
  root = init_trie(f_list)
  # 构建回退指针
  init_fail(root)
  # 实际查找并输出结果
  print(search_AC(s1, root))

aca(list1, f_list)
```

虽然是优化，但这次代码实现反而更简洁了。注意匹配单个词时，一个循环都没有！时间复杂度到了O(1)。但代价也是巨大的，每个结点都存了整个词表长度的dict。设被查找的序列长度为L，生成token次数为M，禁用词序列最大长度为N，序列长度表的长度为K，禁用词个数为D，词表长度为C。总的复杂度结果是：

* 时间复杂度 预处理：构建树+回退指针 O(D·N·C)
* 时间复杂度 推理时 O(M)
* 空间复杂度 O(N·D·C)

虽然单次生成的token时，只需要O(1)的复杂度即可匹配，但词表大小在大模型中可能几万甚至几十万，因此这个存储压力是非常大的。直接用上面的方法恐怕不行。对于这个问题，有些人采用惰性生成，即不单独构建trie图，而是每次失配时，实际找到了指针再放到children中，下次再有这个位置的匹配，就可以直接使用。还有一些方法会只存非root的回退指针，因为对于大词表来说，大部分回退指针值都是root，这样可以节约存储空间。还有一些方案会使用单独的“goto表”，即children和由回退指针构建的dict的字段分开存储，不混在一起。相关方法比较容易改造，这里就不再详细说明了。

普通的AC自动机方法，因为自动机的状态（即树的结点个数）是有限的，因此被叫做“有限自动机”。而注意这里的有限是状态有限，被匹配的输入串可以是无限长度的。而经过trie图优化过的AC自动机，被叫做“确定性有限自动机”，即DFA（Deterministic Finite Automaton）。

这里确定性，指的是状态和当前输入都明确时，转移到下一个状态是确定的。事实上，我们前面实现的普通AC自动机方法，就已经是一个“确定性有限自动机”了，只不过这个状态转移需要遍历回退指针链表才能找到。而优化过之后，只需要查询一次就找到下个状态了，更像DFA的标准实现做法，因此约定俗成，就把这个优化叫做DFA化了。

### 字节级别匹配
前面介绍了很多大模型推理时禁用词表的处理方式，但都是基于token维度的处理，即先将每个禁用词都切分成token序列，再使用前面的算法处理。但大模型分词和我们自然语言中的“字”不是一对一的，而是根据频率分词，一个词可能包含一个字或多个字，甚至还可能包含“半个字”。这样同一个禁用词可以有不同的分词方式，尤其在不同上下文中会不一样。这里举个例子：

```
禁用词：今天天气
分词1：今天 / 天气
分词2：今 / 天 / 天 / 气
分词3：今 / 天天 / 气
带上下文分词4：古今 / 天 / 天气 
带上下文分词5：今天 / 天气很好
带上下文分词6：今天 / 天 / 气死我了
拆字形式分词7：今天 / 天 / 字节E6 / 字节B0 94  （三个字节合并为“气”）
```

从例子中首先可以看到，同一个禁用词有不同的token切分方式，可以组成不同的token序列；其次，上下文中禁用词的前缀和后缀可能与其它字一起组成token；一个字可能被拆分为多个token的场景等。这些场景繁多，枚举数量很大而且容易遗漏，使用token作为禁用词算法的处理单位，并不是一个好方式。

大模型的分词器分词时，可能会将多个字组成一个token，也可能会将一个字作为一个token，还可能会将“半个字”作为一个token。但是一个token中至少包含一个字节，token和字节是包含关系。因此一个token是可以被字节序列表示的。大部分推理引擎使用字节而不是token来处理禁用词问题。下面我们描述一下，如何在字节级别上实现禁用词处理。

首先将禁用词表中每个禁用词以字节序列的形式表示，注意这里无需将最后一个字节剔除。再使用AC自动机算法构建出字典树，回退指针等结构，其中字典树以字节值作为结点边的表示。然后需要构建出禁用词字典树中，每个结点到它能匹配到所有禁用词的“后缀字节序列”。如下图所示，实际上就是将从当前结点出发，遍历到isEnd结点的路径字节值。注意从单个结点出发，可以走到多个isEnd结点，因此这里可能会有多个后缀序列。

​![](/2026/llm-inf-9.png)

获取这个序列有什么用处呢？我们往下看。将全部词表中的每个token变为字节序列的形式。然后我们遍历禁用词字典树中的每个结点，让这个结点的每个后缀序列与字节序列表示的词表进行“前缀匹配”。例如结点B对应后缀序列为EAB，恰好也有一个token对应字节序列为EAB，那么走到结点B时，如果下一个生成的token为字节序列EAB的token，那如果选择这个token，将会导致生成完整的禁用词BEAB。因此需要将这个token对应的logit值设置为-inf。

如果此时还有一个token对应的字节序列为EABC，那它的前缀为EAB也正好对应结点B的后缀，此时如果选择这个token，将会导致生成BEABC，中间也包含完整的禁用词BEAB，因此这个token也要被屏蔽，禁止选择。假设有个token对应的字节序列为EA，如果选择这个token会导致生成BEA，此时还没有形成完整的禁用词，因此并不会禁用这个token。

前缀匹配成功的tokenId直接记录到树的结点结构中，匹配时可以直接使用。从这个角度我们可以看出，在字节级别匹配时，后缀并不是单个字节，而是扩展到了不定长的字节。大模型每生成一个token可能包含多个字节，因此常规的将“最后一个字节剔除作为后缀”的方式是无效的。

由于禁用词字典树处理时要对词表求前缀匹配，因此可以将整个词表构建出另一个独立的字典树，这里不需要构建回退指针。在每个结点结构中直接保存从这个结点往下走可以走到的token值。通过这种方式，在禁用词字典树的结点求前缀匹配时，走到了词表字典树中的某个结点时，就可以直接拿到这个结点作为前缀匹配对应的tokenId。这里再用图表示一下。

​![](/2026/llm-inf-10.png)

最后禁用词字典树的每个结点只需要多输出一个前缀匹配成功的tokenId表即可。注意每个结点的tokenId表也要包含它的回退指针链表中每个结点对应的tokenId表，理由和前面AC自动机的匹配过程一样，即这个序列的中间结果，可能是其它序列的完整匹配。这个部分也可以提前构建好，最终匹配时无需回退。其它的像每个结点的后缀字节序列，词表字典树等，在算法预处理完之后就不需要了。甚至后缀字节序列等内容可以通过算法优化不需要保存。然后我们再来讲一下实际匹配时的场景：

每次token生成时，AC自动机会用当前结点的tokenId表，对logits值进行一遍过滤，如果命中则设置为-inf。然后推理引擎生成token。AC自动机此时会根据trie图找到下一个匹配的结点。可以看到，匹配过程依然非常简单，每生成一个token时，AC自动机本身依然是O(1)的时间复杂度。但由于每生成一个token，更新状态时需要前进token对应的字节数，因此还是有一个小循环。

使用这种方法，预处理的过程就非常复杂了，对应的时间空间复杂度都比较高，这里给出一个比较简单的代码实现供参考（有优化空间）。由于包含模型生成token逻辑，因此这里是Python伪代码：

```python
from collections import deque

# 预设禁用词表，无重复和空串，每个模式串以字节序列表示
f_list = [
  [1,2,3,1,3],
  [1,2,3,1,2,3],
  [1,2,1,3],
  [1,2,3,4,5],
  [1,5]
  # ...
]
# 字节表，需保证包含模式串/匹配串/token序列中的所有值
chars = [1,2,3,4,5]
# 下标表示tokenId，值表示这个token对应的字节序列
tokens_list = [
  [], # 为方便计算，0被弃用，下标从1开始
  [1,2,3],
  [1],
  [4,5],
  [2], [3], [4], [5]
]

# token字典树结点定义
class TokenNode:
  def __init__(self):
    self.children = {}
    self.isEnd = False
    # 从本结点出发能走到哪些token
    self.end_tokens = []

# 禁用词字典树结点
class FNode:
  def __init__(self):
    self.children = {}
    self.fail = None
    self.isEnd = False
    # 路径字节值，初始化结束后可以丢弃
    self.remain_list = []
    # 本结点对应的结束token序列
    self.tokens = []

# 初始化token字典树
def init_token_tree():
  root = TokenNode()
  # 遍历token表，构建常规字典树
  for tokeni in range(1, len(tokens_list)):
    token = tokens_list[tokeni]
    node = root
    for chr in token:
      if chr not in node.children:
        node.children[chr] = TokenNode()
      node = node.children[chr]
      # 将遍历到的tokenId记录到结点中
      node.end_tokens.append(tokeni)
    node.isEnd = True
  return root

# 初始化禁用词字典树
def init_ac_tree():
  root = FNode()
  root.fail = root
  # 根结点的路径字节值等于整个禁用词表
  root.remain_list = f_list
  # 遍历每个禁用词
  for fi in f_list:
    node = root
    # 遍历每个字节
    for i in range(len(fi)):
      if fi[i] not in node.children:
        node.children[fi[i]] = FNode()
      node = node.children[fi[i]]
      # 统一初始化fail指针为root
      node.fail = root
      if i + 1 < len(fi):
        node.remain_list.append(fi[i+1:])
    node.isEnd = True
  return root

# 对单个序列在token字典树中查找，找到则返回end_tokens
def search_token_tree(list1, token_root):
  # 从token_root开始查找token字典树
  token_node = token_root
  # 遍历序列中每个字节
  for chr in list1:
    # 如果字典树无法查找到这个序列，说明不匹配，返回空数组
    if chr not in token_node.children:
      return []
    # 继续向下查找
    token_node = token_node.children[chr]
  return token_node.end_tokens

# 对每个禁用词结点计算结束token
def add_node_tokens(node, token_root):
  # 对当前禁用词结点的 每个结束token序列 计算结束token
  for fi in node.remain_list:
    # 将找到的结束token合并
    node.tokens.extend(search_token_tree(fi, token_root))
  # 递归对每个子结点查找结束token
  for a in node.children:
    add_node_tokens(node.children[a], token_root)

# 构建回退指针
def init_fail(root):
  q = deque()
  q.append(root)
  while q:
    node = q.popleft()
    # 遍历字节表
    for a in chars:
      # 如果这个词存在子结点
      if a in node.children:
        if node is not root:
          node.children[a].fail = node.fail.children[a]
        # 把回退指针链上的所有结束token也作为当前结点结束token
        node.children[a].tokens.extend(node.children[a].fail.tokens)
        q.append(node.children[a])
      else:
        if node is not root:
          node.children[a] = node.fail.children[a]
        else:
          node.children[a] = root

def init():
  # 初始化token字典树
  token_root = init_token_tree()
  # 初始化禁用词字典树
  root = init_ac_tree()
  # 对禁用词字典树每个结点查找结束token
  add_node_tokens(root, token_root)
  # 构建回退指针
  init_fail(root)
  return root

# 单次输出token时，禁用词处理
def f_fun(logits, node):
  # 对logits中命中的每个token设-inf
  for id in node.tokens:
    logits[id] = -torch.inf

# 根据选中token更新状态
def f_refresh(token_id, node):
  # 遍历token对应的字节序列
  for chr in tokens_list[token_id]:
    # 对应的在树中更新结点
    # 此时不用判断是否合法，因为不合法的数据在前面已经排除了
    node = node.children[chr]
  return node

# 大模型输出的tokenId序列
output_token_ids = []

def main():
  # 初始化算法
  root = init()
  node = root
  while True:
    # 生成logits
    logits = gen_logits()
    # 单次输出token时，禁用词处理
    f_fun(logits, node)
    # 获取tokenId
    token_id = get_token(logits)
    # 根据选中token更新状态
    node = f_refresh(token_id, node)
    # 放入输出序列
    output_token_ids.append(token_id)
    # 符合条件则终止输出token
    if is_end(output_token_ids): break

main()
```

虽然我们考虑了禁用词生成不同token的场景使用字节级别的方式去屏蔽，但还是屏蔽不完。比如中文禁用词可以用拼音形式写，可以有近义词，半角全角，中间加空格或其它符号，编码变体等等很多方式可以绕过，因此仅在token输出时做禁用词控制，效果是不好的。因此很多模型都会在训练时进行针对性的训练，例如拒绝训练，安全RLHF等等，将拒绝回答变为模型内部的能力。

## 约束解码简介
广义上的约束解码概念是指在大模型每一次生成token时，通过干预候选token的概率分布，从而引导模型输出满足条件的结果。从广义角度来说，本文讲的所有方法都是通过置logit为-inf来影响概率和输出结果，因此本文的所有内容都是广义的约束解码。

大模型不止可以生成自然语言文本，还可以生成代码，生成XML，JSON等规范化格式的数据。尤其是现在Agent工具的流行，大模型和Agent通信，指示Agent调用各种工具的指令，就是使用JSON格式来传送的。这些指令是在JSON的基础上约定了数据协议规范，例如type/properties等字段名，有些也对值的类型或格式有具体要求。这种约定的规范协议一般叫做JSON Schema，可以在语法上确保数据是符合协议要求，有点类似于JavaScript中的TypeScript。

狭义上的约束解码，或者说大家一般认为的约束解码任务，指的是约束大模型生成的数据符合代码/JSON等规范化数据格式，甚至可以符合JSON Schema等数据协议要求。这种任务不像禁用词那样是静态词表约束，而是上下文相关的动态结构化规则，因此约束解码要比禁用词任务难度高很多。

约束解码用到的思路和算法，与自动机和编译原理知识有关。主要有两个步骤：描述规则；写适配大模型token生成的规则编译器。其中规则按照能力和由易到难的程度主要有三种：

1. 正则表达式（简化版）
2. CFG 上下文无关文法
3. JSON Schema

不同的规则对应的编译器算法也不一样。为什么这里要自己写编译器？因为大模型是逐个token生成的，生成一个token编译器对应的自动机前进一步。而普通的正则/编程语言编译器是输入完整的数据文本，输出编译结果。两个任务并不相同，因此需要单独编写适配大模型推理的编译器。而且普通编译器处理的是字符级别文本，但是大模型处理的是token级别数据，对应的处理方式也有较大差别。

约束解码的算法思想，实现代码和工程优化都比较复杂，需要单独研究，不适合作为文章内的一节简单描述。而且这些编译知识相对其它大模型算法比较独立，因此我们这里就不讨论算法思路和实现了，以后有机会单独写文章描述。

## 总结
本文描述了大模型推理时在采样前进行的置-inf操作，将不希望模型选中的token的概率设置为0，避免被选中。在推理引擎中，这类修改logits向量的操作被叫做Logit Processor。这部分偏向于传统算法的领域，是算法思想在大模型领域的应用。文章从简单场景到复杂场景，循序渐进描述的，且更复杂的算法中经常包含简单算法部分思路。本文主要包含以下场景：

1. 单个token处理：直接禁用
2. EOS控制：根据当前输出序列的长短控制EOS标记
3. no-repeat-ngram：输出禁止出现长度为n的重复序列
4. 禁用词：预设禁用词表，输出禁止出现表中的任何禁用词
5. 约束解码：输出符合JSON等数据/代码格式等（并未详细介绍）

## 参考
- 【AI】大模型推理解码全解析：惩罚项、温度、截断与采样\
  https://jzplp.github.io/2026/llm-inference.html
- 【AI】大模型本地部署与量化：Ollama、transformers、llama.cpp实践\
  https://jzplp.github.io/2026/llm-deploy.html
- (ICML25)formatron: 一个新的高性能约束解码引擎\
  https://zhuanlan.zhihu.com/p/1923979542109860259
- 如何让大语言模型输出JSON格式？\
  https://www.zhihu.com/question/656512469
- 一个 token 决定模型”该不该闭嘴”：大模型词表分析\
  https://zhuanlan.zhihu.com/p/2104586631990849750
- 【AI】大模型参数训练原理：Softmax/损失函数交叉熵/反向传播/梯度下降优化器/学习率调度器/训练数据划分\
  https://jzplp.github.io/2026/llm-param.html

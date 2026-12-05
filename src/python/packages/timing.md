# 时间与进度管理

## `time`

`time` 模块提供几种常用函数:

| 函数 | 含义 | 适用场景 |
| --- | --- | --- |
| `time.time()` | 当前 Unix 时间戳, 单位为秒 | 记录绝对时间, 日志 |
| `time.perf_counter()` | 高精度单调计时器 | 测量代码运行时间 |
| `time.strftime()` | 把时间结构格式化为字符串 | 生成可读时间 |
| `time.localtime()` | 把时间戳转换为本地时间结构 | 日志时间 |

### 运行时间测量

测量运行时间:

```python
import time

start = time.perf_counter()
total = sum(i * i for i in range(1_000_000))
elapsed = time.perf_counter() - start

print(f"sum={total}, elapsed={elapsed:.4f} s")
```

如果需要比较两段短代码的性能, 标准库 `timeit` 会自动重复多次, 返回总运行时间:

```python
import timeit

number = 100_000
elapsed = timeit.timeit("sum(range(1000))", number=number)
print(elapsed)  # 总时间
print(elapsed / number)  # 平均时间
```

### 绝对时间读取

记录时间戳并转换为可读格式:

```python
import time

timestamp = time.time()
local_time = time.strftime("%Y-%m-%d %H:%M:%S", time.localtime(timestamp))
print(timestamp, local_time)
```

## `tqdm`

`tqdm` 可以把任意可迭代对象包装成带进度条的循环:

```python
import time
from tqdm import tqdm

for index in tqdm(range(20), desc="Processing", unit="step"):
    time.sleep(0.05)
```

进度条会显示当前进度, 已用时间, 迭代速度与预计剩余时间. 常用参数:

| 参数 | 含义 |
| --- | --- |
| `desc` | 进度条前面的描述文字 |
| `unit` | 单位, 例如 `"event"`, `"step"` |
| `unit_scale` | 自动使用 k, M, G 等前缀显示数量 |
| `total` | 总迭代次数, 用于手动更新 |
| `leave` | 结束后是否保留进度条 |
| `disable` | 是否关闭进度条 |

分批处理时, 可以手动更新进度:

```python
import time
from tqdm import tqdm

data = list(range(20))
batches = [data[start:start + 5] for start in range(0, len(data), 5)]

with tqdm(total=len(data), desc="Processing", unit="item") as progress:
    for batch in batches:
        time.sleep(0.5)
        progress.update(len(batch))
```

这里的 `time.sleep(0.5)` 只是模拟处理耗时, 实际使用时替换为处理 `batch` 的代码.

嵌套循环时, 内层进度条可以设置 `leave=False`, 结束后自动清除, 避免输出过多行:

```python
import time
from tqdm import tqdm

batches = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]

for batch in tqdm(batches, desc="Batch"):
    for _ in tqdm(batch, desc="Item", leave=False):
        time.sleep(0.5)
```

在进度条运行时, 普通 `print()` 可能打乱显示. 可以使用 `tqdm.write()` 输出消息:

```python
import time
from tqdm import tqdm

with tqdm(total=3, desc="Processing") as progress:
    for index in range(3):
        time.sleep(1)
        progress.update(1)
        tqdm.write(f"finished step {index}")
        # print(f"finished step {index}")
```

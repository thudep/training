# 高效数值计算 `numpy`

NumPy 是 Python 科学计算的基础库. 它提供了固定类型, 连续存储的多维数组 `ndarray`, 并把大量运算交给底层的 C 与 Fortran 代码执行. 同样一段计算, 用 NumPy 写通常比纯 Python 循环快一到两个数量级, 代码也更接近数学表达式.

## 数组的属性与创建

```python
import numpy as np

energy = np.array([0.25, 0.51, 0.66, 1.17, 1.33])
print(energy)           # [0.25 0.51 0.66 1.17 1.33]
print(energy.shape)     # (5,)
print(energy.ndim)      # 1
print(energy.dtype)     # float64
```

其中 `shape` 是数组的形状, `ndim` 是维度数, `dtype` 是元素类型. 与 Python List 不同, NumPy 数组要求所有元素类型一致, 这也是它能高效存储与运算的原因.

常用的创建函数:

```python
import numpy as np

np.zeros(5)             # 长度为 5 的全零数组
np.ones((2, 3))         # 2 行 3 列的全一数组
np.arange(0, 10, 2)     # 从 0 到 8, 步长为 2
np.linspace(0, 3, 7)    # 0 到 3 之间均匀取 7 个点
```

### 数组的保存与读取

NumPy 提供了专门的二进制格式, 可以原样保存数组的形状, 元素类型与数据:

```python
import numpy as np

energy = np.array([0.25, 0.51, 0.66, 1.17, 1.33])
np.save("energy.npy", energy)

loaded = np.load("energy.npy")
print(loaded)           # [0.25 0.51 0.66 1.17 1.33]
print(loaded.dtype)     # float64
```

`np.save()` 保存单个数组为 `.npy` 文件, `np.load()` 读回的结果与保存前的形状, 类型一致.

多个数组可以保存为 `.npz` 文件:

```python
import numpy as np

energy = np.array([0.25, 0.51, 0.66, 1.17, 1.33])
counts = np.array([3021, 2483])

np.savez("spectrum.npz", energy=energy, counts=counts)

data = np.load("spectrum.npz")
print(data.files)       # ['energy', 'counts']
print(data["energy"])   # [0.25 0.51 0.66 1.17 1.33]
```

`np.savez()` 以关键字参数保存多个数组, 读取时按键名访问. 需要压缩时使用 `np.savez_compressed()`, 适合体积较大的数据.

## 数组的操作

### 索引与切片

以下给出一个二维数组做索引与切片的例子:

```python
import numpy as np

counts = np.array([[1, 2, 3], [4, 5, 6]])

print(counts[0, 1])         # 2
print(counts[:, 1])         # [2 5]
print(counts[1, :2])        # [4 5]
print(counts[counts > 3])   # [4 5 6]
```

布尔索引会返回满足条件的元素组成的新数组. 也可以用它修改元素:

```python
import numpy as np

counts = np.array([[1, 2, 3], [4, 5, 6]])

counts[counts < 3] = 0
print(counts)
```

会输出:

```text
[[0 0 3]
 [4 5 6]]
```

需要注意, 切片通常返回原数组的视图, 而不是副本. 修改切片会影响原数组:

```python
import numpy as np

values = np.array([1, 2, 3, 4])
part = values[1:3]
part[0] = 100
print(values)  # [  1 100   3   4]
```

如果需要独立副本, 请使用 `.copy()`.

### 数组运算与广播

#### 基本规则

NumPy 的算术运算默认对数组中的每个元素逐个进行:

```python
import numpy as np

energy = np.array([0.5, 1.0, 1.5, 2.0])

print(energy * 2)       # [1. 2. 3. 4.]
print(np.sqrt(energy))  # [0.7071 1.     1.2247 1.4142]
print(energy.sum())     # 5.0
print(energy.mean())    # 1.25
print(energy.std())     # 0.5590
```

这类逐元素函数称为通用函数 (`ufunc`), 例如 `np.exp`, `np.log`, `np.sin`, `np.sqrt`. 它们比在 Python 中写循环快得多.

不同形状的数组之间可以进行广播. 例如, 一个二维数组加上一个一维数组:

```python
import numpy as np

counts = np.arange(12).reshape(3, 4)
print(counts + np.array([10, 20, 30, 40]))
```

输出:

```text
[[10 21 32 43]
 [14 25 36 47]
 [18 29 40 51]]
```

广播的基本规则是: 从末尾维度开始比较, 两个维度相等, 或其中一个为 1, 就可以广播; 否则报错. 上面的例子中, 一维数组被视为形状 `(1, 4)`, 然后沿行方向复制.

#### 维度扩展

如果两个一维数组需要两两相加, 可以先用 `None` 或 `np.newaxis` 增加一个维度:

```python
import numpy as np

energy = np.array([1.0, 2.0, 3.0])
offset = np.array([0.1, 0.2])

print(energy[:, None].shape)        # (3, 1)
print(offset[np.newaxis, :].shape)  # (1, 2)
print(energy[:, None] + offset[None, :])
```

相加的结果输出:

```text
[[1.1 1.2]
 [2.1 2.2]
 [3.1 3.2]]
```

#### 按轴运算

```python
import numpy as np

counts = np.arange(12).reshape(3, 4)
print(counts.sum(axis=0))  # [12 15 18 21]
print(counts.sum(axis=1))  # [ 6 22 38]
```

`axis=0` 表示沿第 0 维 (行) 压缩, 得到每一列的和; `axis=1` 得到每一行的和.

#### 拼接与合并

`np.concatenate()` 沿已有的轴连接数组. 对于一维数组:

```python
import numpy as np

first = np.array([1, 3, 5])
second = np.array([2, 4, 6])
print(np.concatenate([first, second]))  # [1 3 5 2 4 6]
```

二维数组需要指定 `axis`: `axis=0` 按行连接, `axis=1` 按列连接:

```python
import numpy as np

matrix = np.arange(6).reshape(2, 3)
print(np.concatenate([matrix, matrix], axis=0).shape)  # (4, 3)
print(np.concatenate([matrix, matrix], axis=1).shape)  # (2, 6)
```

`np.stack()` 会新建一个轴, 因此要求所有数组形状相同:

```python
import numpy as np

first = np.array([1, 3, 5])
second = np.array([2, 4, 6])

print(np.stack([first, second]))
print(np.stack([first, second], axis=1))
```

输出:

```text
[[1 3 5]
 [2 4 6]]

[[1 2]
 [3 4]
 [5 6]]
```

`stack` 的结果比输入多一维, 而 `concatenate` 不增加维度.

#### 条件赋值

`np.where(condition, x, y)` 根据条件逐元素选择, 条件为真时取 `x`, 否则取 `y`:

```python
import numpy as np

counts = np.array([5, 12, 8, 20])
print(np.where(counts > 10, "hi", "lo"))    # ['lo' 'hi' 'lo' 'hi']
print(np.where(counts > 10, counts, 0))     # [ 0 12  0 20]
```

只传入条件时, `np.where()` 返回满足条件的下标:

```python
import numpy as np

counts = np.array([5, 12, 8, 20])
indices = np.where(counts > 10)
print(indices)          # (array([1, 3]),)
print(counts[indices])  # [12 20]
```

`np.where()` 中的 `x` 与 `y` 既可以是标量, 也可以是数组, 并遵循广播规则.

#### 排序

`np.sort()` 返回排序后的新数组, 原数组保持不变:

```python
import numpy as np

values = np.array([3, 1, 4, 1, 5])
print(np.sort(values))  # [1 1 3 4 5]
print(values)           # [3 1 4 1 5]
```

### 随机数

科研模拟中经常需要生成随机数. NumPy 推荐使用 `default_rng()` 创建随机数生成器:

```python
import numpy as np

rng = np.random.default_rng(2026)

print(rng.uniform(0.0, 1.0, 5))                 # 均匀分布
print(rng.normal(loc=0.0, scale=1.0, size=5))   # 正态分布
print(rng.poisson(lam=100.0, size=5))           # 泊松分布
```

传入相同的种子会得到相同的随机序列, 这对复现实验结果很重要. 不同版本的 NumPy 可能改变默认生成器的具体算法, 因此长期项目应记录 NumPy 版本与种子.

`rng.choice()` 可以按给定概率从离散集合中采样:

```python
import numpy as np

rng = np.random.default_rng(2026)

energies = np.array([0.25, 0.66, 1.17, 1.33])
weights = np.array([1.0, 2.0, 5.0, 4.0])
probability = weights / weights.sum()

samples = rng.choice(energies, size=10, p=probability)
print(samples)
```

输出结果为:

```text
[0.66 1.17 1.17 1.17 1.17 1.33 1.33 0.66 1.17 1.17]
```

`p` 必须是一组非负且总和为 1 的概率. 如果省略 `p`, 则默认等概率采样. `replace=False` 表示不放回采样, 此时样本数不能超过集合大小.

除了 `choice`, NumPy 还提供 `rng.integers`, `rng.exponential`, `rng.gamma` 等函数, 覆盖常见的概率分布.

## 计算性能

**NumPy 向量化**是指把对整个数组的操作写成数组表达式, 而不是在 Python 中逐元素循环. 向量化代码通常更短, 更接近数学表达式, 也更容易利用 CPU 的 SIMD 指令; 但它不等于自动多核并行, 主要减少的是解释器与循环开销. 对于非常大的数组, 向量化可能产生临时数组, 需要留意内存占用.

下面用同一个平方和计算比较三种实现: 纯 Python 循环, NumPy 向量化与 Numba 编译. 完整代码如下:

```python
import time
import numpy as np
from numba import njit

N_SAMPLES = 10_000_000


def sum_squares_python(values):
    "纯 Python 循环"
    total = 0.0
    for value in values:
        total += value * value
    return total

def sum_squares_numpy(values):
    "NumPy 向量化"
    return np.sum(values**2)

@njit
def sum_squares_numba(values):
    "Numba 编译后的循环"
    total = 0.0
    for value in values:
        total += value * value
    return total


def measure(function, values):
    "返回函数结果与运行时间"
    start = time.perf_counter()
    result = function(values)
    elapsed = time.perf_counter() - start
    return result, elapsed


def main():
    "比较三种计算方法的性能"
    values = np.linspace(0.0, 1.0, N_SAMPLES)
    sum_squares_numba(values[:10])  # 预热, 触发编译

    python_result, python_time = measure(sum_squares_python, values)
    numpy_result, numpy_time = measure(sum_squares_numpy, values)
    numba_result, numba_time = measure(sum_squares_numba, values)

    print(f"Python: {python_time:.3f} s, result={python_result:.6f}")
    print(f"NumPy:  {numpy_time:.3f} s, result={numpy_result:.6f}, "
          f"speedup={python_time / numpy_time:.1f}x")
    print(f"Numba:  {numba_time:.3f} s, result={numba_result:.6f}, "
          f"speedup={python_time / numba_time:.1f}x")


if __name__ == "__main__":
    main()
```

`measure()` 统一使用 `time.perf_counter()` 计时. Numba 版本在第一次调用时编译, 因此先用 `values[:10]` 预热一次; 后面的计时不再包含编译时间.

某次运行结果如下:

```text
Python: 0.691 s, result=3333333.500000
NumPy:  0.037 s, result=3333333.500000, speedup=18.8x
Numba:  0.005 s, result=3333333.500000, speedup=127.2x
```

两个 `speedup` 都相对于纯 Python 版本. 具体数值与机器有关, 但 NumPy 通常快数倍到数十倍, Numba 可以快两个数量级.

使用 Numba 时需要注意:
- 第一次调用包含编译时间, 计时前应先调用一次完成编译.
- 并非所有 Python 代码都能被 Numba 编译, 例如复杂的容器操作与动态类型.
- 对已经能用 NumPy 向量化的代码, 优先使用 NumPy, 代码更简单.

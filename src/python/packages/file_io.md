# 文件交互

## 文本文件

Python 内置的 `open()` 可以打开文本文件:

```python
with open("helloworld.txt", "w", encoding="utf-8") as file:
    file.write("Hello,\n")
    file.write("World!\n")
```

这里的 `with` 语句会在代码块结束时自动关闭文件, 即使中途出现异常也能正确释放资源.

读取时逐行迭代即可:

```python
with open("helloworld.txt", encoding="utf-8") as file:
    for line in file:
        print(line.rstrip())
```

`line` 末尾带有换行符, 因此用 `rstrip()` 去掉.

`open()` 的常用模式如下:

| 模式 | 含义 |
| --- | --- |
| `"r"` | 只读, 文件必须存在 |
| `"w"` | 只写, 文件不存在时创建, 存在时清空 |
| `"a"` | 追加, 在文件末尾写入 |
| `"x"` | 独占创建, 文件已存在时报错 |
| `"r+"` | 读写, 文件必须存在 |
| `"rb"`, `"wb"` | 二进制读写 |

处理中文或其他非 ASCII 字符时, 建议显式指定 `encoding="utf-8"`, 避免不同操作系统默认编码不一致.

## CSV 文件

CSV (Comma-Separated Values) 是一种常见的纯文本数据存储格式: 每一行代表一条记录, 每一列代表一个字段, 不同字段之间使用 `,` 隔开. 该格式也可以用 Excel 打开并进行读写, 只是无法保存公式与格式.

Python 标准库 `csv` 可用来处理这类文件:

```python
import csv

rows = [
    ("NaI", 1.1732, 3021),
    ("NaI", 1.3325, 2483),
]

with open("data.csv", "w", newline="", encoding="utf-8") as file:
    writer = csv.writer(file)
    writer.writerow(["detector", "energy_MeV", "counts"])
    writer.writerows(rows)
```

读取时可以使用 `csv.reader`, 也可以使用按列名访问的 `csv.DictReader`:

```python
import csv

with open("data.csv", newline="", encoding="utf-8") as file:
    for row in csv.DictReader(file):
        print(row["detector"], row["energy_MeV"], row["counts"])
```

如果[文件](https://git.tsinghua.edu.cn/dep-training/python-example/-/blob/master/data/Co60_Spectrum.csv)全部是数值, 用 NumPy 读写更方便:

```python
import numpy as np

table = np.loadtxt("Co60_Spectrum.csv", delimiter=",", skiprows=1)
channel = table[:, 0]
counts = table[:, 1]

np.savetxt(
    "output.csv",
    np.column_stack((channel, counts)),
    delimiter=",",
    header="channel,counts",
    comments="",
    fmt="%d,%d",
)
```

数据带列名, 列类型不一致或需要做筛选时, 第三方包 `pandas` 往往更省事:

```python
import pandas as pd

frame = pd.read_csv("Co60_Spectrum.csv")
print(frame.head())
print(frame["counts"].describe())
```

`pandas` 的 `DataFrame` 支持按列名访问, 条件筛选, 分组统计与缺失值处理, 适合表格型数据. 如果数据只是纯数值矩阵, 直接用 NumPy 更轻量.

几种常见读取方式的对比:

| 工具 | 适用场景 | 特点 |
| --- | --- | --- |
| `open()` | 自定义文本格式 | 最灵活, 需要自己解析 |
| `csv` | 标准 CSV | 标准库, 能正确处理引号与分隔符 |
| `numpy.loadtxt()` | 纯数值表格 | 直接得到数组, 速度快 |
| `pandas.read_csv()` | 带列名, 混合类型 | 功能丰富, 适合数据分析 |

## HDF5 文件

HDF5 是一种层次化的二进制数据格式, 适合存储规模较大, 结构较复杂的科研数据. 一个 HDF5 文件可以看作一个文件系统:
- File: 文件本身.
- Group: 类似目录, 可以包含子 Group 与 Dataset.
- Dataset: 实际存储的多维数组.
- Attribute: 附加在 File, Group 或 Dataset 上的元数据, 例如单位, 探测器型号, 随机种子.

在 VS Code 中, 可以下载 H5Web 扩展可视化浏览 HDF5 文件.

使用 `h5py` 创建文件:

```python
import h5py
import numpy as np

counts = np.random.default_rng(2026).poisson(100, 1024)
edges = np.linspace(0.0, 3.072, 1025)

with h5py.File("spectrum.h5", "w") as file:
    group = file.create_group("spectrum")
    dataset = group.create_dataset("counts", data=counts, compression="gzip")
    dataset.attrs["unit"] = "counts"
    group.create_dataset("energy_edges_MeV", data=edges)
    file.attrs["detector"] = "NaI"
    file.attrs["operator"] = "student"
```

`compression="gzip"` 可以在写入时压缩数据, 代价是读写速度略有下降. HDF5 还支持分块 (`chunks`) 与部分读写, 这些特性适合超大规模的实验数据.

读取时按路径访问:

```python
import h5py
import numpy as np

with h5py.File("spectrum.h5", "r") as file:
    counts = np.asarray(file["spectrum/counts"][:])
    edges = np.asarray(file["spectrum/energy_edges_MeV"][:])
    print(counts.shape, edges.shape)
    print(dict(file.attrs))
    print(dict(file["spectrum/counts"].attrs))
```

`[:]` 会把数据集的内容读入内存, 得到一个普通的 NumPy 数组. 如果只写 `file["spectrum/counts"]`, 得到的是 Dataset 对象, 后续仍可按需切片读取, 适合处理大到无法一次性载入的数据.

三种格式的选择可以概括为:

| 格式 | 优点 | 局限 | 典型用途 |
| --- | --- | --- | --- |
| TXT | 简单, 可直接查看 | 体积大, 无结构 | 小型参数, 日志 |
| CSV | 通用, 表格软件可打开 | 只有二维表, 体积较大 | 中小规模表格数据 |
| HDF5 | 层次结构, 压缩, 部分读写 | 二进制, 需专用工具查看 | 大规模科学数据 |

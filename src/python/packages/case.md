# 综合案例: Co-60 多道能谱模拟与分析

本案例把前面的工具组合成一个完整流程:

```text
参考能谱 CSV
    │ 1. 读取计数列
    ▼
道址概率分布 p(c)
    │ 2. rng.choice 采样与 np.bincount 统计
    ▼
多道能谱 counts[1024]
    │ 3. HDF5 保存与读取
    │ 4. 中值滤波
    │ 5. find_peaks 寻峰
    │ 6. 绘图
    ▼
峰位, 图像与结果
```

## 0. 准备

[案例](https://git.tsinghua.edu.cn/dep-training/python-example/-/tree/master/26_case)脚本为 `co60_spectrum.py`, 配置文件为同目录下的 `config.yaml`, 参考能谱为 [`Co60_Spectrum.csv`](https://git.tsinghua.edu.cn/dep-training/python-example/-/blob/master/data/Co60_Spectrum.csv).
另有两个 notebook 供学习与练习使用:
- `co60_case_complete.ipynb`: 完整版, 可直接运行.
- `co60_case_todo.ipynb`: 待补充版, 保留 TODO 与检查点.

案例的参数集中在 `config.yaml`:

```yaml
simulation:
  reference_file: data/Co60_Spectrum.csv
  events: 100_000_000
  batch_size: 1_000_000
  seed: 2026

mca:
  channels: 1024

analysis:
  smooth_window: 5
  prominence: 1000
  distance: 20
  channel_min: 600
  channel_max: 850

plot:
  xlim_channels: [0, 1023]
  dpi: 300

output:
  hdf5_file: output/co60_simulated.h5
  figure_file: output/co60_spectrum.png
```

导入依赖并读取配置:

```python
from pathlib import Path

import h5py
import matplotlib.pyplot as plt
import numpy as np
import yaml
from scipy.ndimage import median_filter
from scipy.signal import find_peaks
from tqdm.auto import tqdm

BASE_DIR = Path.cwd()
CONFIG = yaml.safe_load((BASE_DIR / "config.yaml").read_text(encoding="utf-8"))
OUTPUT_DIR = BASE_DIR / "output"
OUTPUT_DIR.mkdir(exist_ok=True)
```

## 1. 读取参考能谱

参考能谱文件有两列:

```csv
channel,counts
0,5183
1,5252
2,5489
...
```

共 1024 道, 道址从 0 到 1023. 谱中有两个显著的 Co-60 特征峰, 低能区还有反散射峰, 中间为康普顿连续谱.

![Co-60 参考能谱](../image/co60_reference.png)

CSV 的第一列是从 0 开始连续递增的道址, 与行号一一对应, 因此不需要读入, 直接用 `np.arange()` 生成即可, 故使用 `usecols=1` 只读取计数列:

```python
reference_counts = np.loadtxt(
    BASE_DIR / CONFIG["simulation"]["reference_file"],
    delimiter=",",
    skiprows=1,
    usecols=1,
)
reference_channels = np.arange(reference_counts.size, dtype=np.int64)
probability = reference_counts / reference_counts.sum()
```

`probability` 是每个道址的采样概率. 由于计数是非负的, 归一化后即可作为离散概率分布.

## 2. 随机采样与多道统计

模拟的核心是按照参考能谱的概率分布抽取大量道址:

```python
rng = np.random.default_rng(CONFIG["simulation"]["seed"])
sampled_channels = rng.choice(
    reference_channels,
    size=CONFIG["simulation"]["events"],
    p=probability,
)
```

`sampled_channels` 中每个元素代表一次探测器事件的道址 (样本数越多, 统计涨落越小), 然后可以用 `np.bincount()` 统计每个道址的计数:

```python
spectrum = np.bincount(sampled_channels, minlength=CONFIG["mca"]["channels"])
```

`np.bincount()` 统计非负整数数组中每个值出现的次数. 返回数组的第 `i` 个元素就是道址 `i` 的计数, `minlength` 保证输出长度至少为 1024.

实际代码会分批采样, 这样当需要采样的数目过大时 (达到 G 量级), 可以控制内存使得程序不至于挂掉:

```python
rng = np.random.default_rng(CONFIG["simulation"]["seed"])
n_events = CONFIG["simulation"]["events"]
batch_size = CONFIG["simulation"]["batch_size"]
n_channels = CONFIG["mca"]["channels"]

spectrum = np.zeros(n_channels, dtype=np.int64)
with tqdm(total=n_events, desc="Sampling", unit="event", unit_scale=True) as progress:
    for start in range(0, n_events, batch_size):
        n_sample = min(batch_size, n_events - start)
        amplitudes = rng.choice(reference_channels, size=n_sample, p=probability)
        spectrum += np.bincount(amplitudes, minlength=n_channels)
        progress.update(n_sample)
```

这里的事件之间相互独立, 每个道址的计数服从多项分布; 当道数较多而单道概率较小时, 可以用泊松分布近似. 这正是能谱统计涨落的来源.

实际的多道统计中, 实际上直接得到的是连续分布的脉冲幅度 (经过 ADC 后会变成离散的, 但其有效位数一般多于道址位数), 需要先将其转化为离散的道址, 然后再统计.

## 3. HDF5 保存与读取

模拟得到的能谱可以保存为 HDF5:

```python
hdf5_path = BASE_DIR / CONFIG["output"]["hdf5_file"]
hdf5_path.parent.mkdir(parents=True, exist_ok=True)

with h5py.File(hdf5_path, "w") as h5file:
    group = h5file.create_group("spectrum")
    dataset = group.create_dataset("counts", data=spectrum, compression="gzip")
    dataset.attrs["unit"] = "counts"
    h5file.attrs["source"] = "Co-60"
    h5file.attrs["events"] = n_events
    h5file.attrs["seed"] = CONFIG["simulation"]["seed"]
```

读取并检查:

```python
with h5py.File(hdf5_path, "r") as h5file:
    loaded_counts = h5file["spectrum/counts"][:]
    source = h5file.attrs["source"]
    stored_events = h5file.attrs["events"]
```

道址是连续整数, 不必额外存储, 读取后用 `np.arange(loaded_counts.size)` 生成即可. 属性中保存了放射源, 事件数与随机种子, 后续分析时可以据此复现实验.

## 4. 中值滤波

模拟能谱带有统计涨落, 直接寻峰容易把噪声当成峰. 常用做法是先平滑, 再寻峰. 案例使用中值滤波, 窗口大小由 `analysis.smooth_window` 控制:

```python
smoothed = median_filter(loaded_counts, size=CONFIG["analysis"]["smooth_window"])
```

中值滤波用窗口内计数的中位数代替中心道的计数, 可以抑制孤立的涨落尖峰, 也不会像均值那样被个别大值拉高. 窗口越大平滑越强, 但也更容易压低峰顶或使相邻峰合并; 对于 1024 道的能谱, 5 道是一个较保守的起点.

## 5. 寻峰与保存分析结果

寻峰使用 `scipy.signal.find_peaks()`. 只在 600 到 850 道内寻找, 避开低能区的反散射峰与高道区的边缘:

```python
start = CONFIG["analysis"]["channel_min"]
stop = CONFIG["analysis"]["channel_max"] + 1
indices, properties = find_peaks(
    smoothed[start:stop],
    prominence=CONFIG["analysis"]["prominence"],
    distance=CONFIG["analysis"]["distance"],
)
indices += start
peak_channels = indices
peak_counts = smoothed[indices]
```

`find_peaks()` 返回切片内的局部下标, 加上 `start` 就得到全局道址. 由于道址是从 0 开始的连续整数, 下标本身就是道址.

关键参数:

| 参数 | 含义 |
| --- | --- |
| `height` | 峰的最小高度 |
| `prominence` | 峰的显著度, 即峰顶相对两侧最低点的高差 |
| `distance` | 相邻峰之间的最小间隔, 单位为采样点 |
| `width` | 峰宽范围 |

`prominence` 比单纯的 `height` 更稳健, 因为它考虑了峰相对于局部本底的高度 (实际上 `prominece` 最好使用绝对与相对共同限制, 可以避免因为绝对总计数的提高而导致误判, 同学们可以自行完善). `distance` 可以避免在同一个峰上重复检测. `properties` 中保存了每个峰的显著度, 左右基点等信息, 可用于后续筛选.

分析完成后, 可以用追加模式把平滑结果与峰位写入同一个 HDF5 文件:

```python
with h5py.File(hdf5_path, "a") as h5file:
    group = h5file.create_group("analysis")
    group.create_dataset("smoothed_counts", data=smoothed, compression="gzip")
    group.create_dataset("peak_channels", data=peak_channels)
    group.create_dataset("peak_counts", data=peak_counts)
```

这样, 原始模拟能谱与后续分析结果便成功地保存在同一个文件中.

## 6. 绘图

同一张图上画出原始能谱, 平滑能谱与检测到的峰:

```python
channels = np.arange(loaded_counts.size)

fig, axes = plt.subplots(figsize=(8, 5))
axes.plot(channels, loaded_counts, color="0.75", linewidth=0.8, label="Simulated")
axes.plot(channels, smoothed, color="tab:blue", linewidth=1.2, label="Smoothed")
axes.plot(peak_channels, peak_counts, "v", color="tab:red", markersize=7,
          label="Detected peaks")
for channel, height in zip(peak_channels, peak_counts):
    axes.annotate(f"Ch {channel}", xy=(channel, height), xytext=(0, 10),
                  textcoords="offset points", ha="center", fontsize=9)

axes.set_xlim(CONFIG["plot"]["xlim_channels"])
axes.set_ylim(0.0, loaded_counts.max() * 1.1)
axes.set_xlabel("Channel")
axes.set_ylabel("Counts")
axes.set_title("Simulated Co-60 Gamma Spectrum")
axes.grid(alpha=0.3)
axes.legend()
fig.tight_layout()

figure_path = BASE_DIR / CONFIG["output"]["figure_file"]
fig.savefig(figure_path, dpi=CONFIG["plot"]["dpi"])
plt.show()
plt.close(fig)
```

灰色线是模拟得到的原始能谱, 蓝色线是平滑后的能谱, 红色三角标出检测到的峰. 纵轴上限取最大计数的 1.1 倍, 可以给峰顶的文字标注留出空间.

![模拟能谱与寻峰结果](../image/co60_spectrum.png)

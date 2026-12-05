# 数据可视化 `matplotlib`

Matplotlib 是 Python 最常用的绘图库. 它的核心对象只有两个:

- `Figure`: 一张画布, 可以包含一个或多个子图.
- `Axes`: 一个具体的绘图区域, 包含坐标轴, 曲线, 文字等.

推荐使用面向对象的写法 `fig, ax = plt.subplots()`, 而不是依赖全局状态的 `plt.plot()`. 前者在绘制多子图时更清晰.

## 常见图像类型

### 函数图

函数图用连续的横坐标计算函数值, 再用 `ax.plot()` 画成平滑曲线, 下面给出两个高斯函数的例子:

```python
import matplotlib.pyplot as plt
import numpy as np

energy = np.linspace(0.0, 2.0, 400)
narrow = 100.0 * np.exp(-0.5 * ((energy - 1.17) / 0.05) ** 2)
wide = 60.0 * np.exp(-0.5 * ((energy - 1.17) / 0.10) ** 2)

fig, ax = plt.subplots(figsize=(6, 4))
ax.plot(energy, narrow, label="sigma = 0.05")
ax.plot(energy, wide, label="sigma = 0.10")
ax.set_xlabel("Energy (MeV)")
ax.set_ylabel("Counts")
ax.set_title("Gaussian Functions")
ax.grid(alpha=0.3)
ax.legend()
fig.tight_layout()
fig.savefig("function_plot.png", dpi=200)
plt.show()
plt.close(fig)
```

![函数图示例](../image/mpl_function.png)

### 折线图

实验数据通常是离散点, 可以用带标记的折线或带误差棒的折线表示:

```python
import matplotlib.pyplot as plt
import numpy as np

energy = np.array([0.25, 0.66, 1.17, 1.33])
counts = np.array([320, 680, 3021, 2483])
errors = np.array([35, 70, 180, 160])

fig, ax = plt.subplots(figsize=(6, 4))
ax.errorbar(energy, counts, yerr=errors, fmt="o-", color="tab:red",
            capsize=4, label="Measurement")
ax.set_xlabel("Energy (MeV)")
ax.set_ylabel("Counts")
ax.set_title("Measured Spectrum")
ax.grid(alpha=0.3)
ax.legend()
fig.tight_layout()
fig.savefig("data_line.png", dpi=200)
plt.show()
plt.close(fig)
```

`fmt="o-"` 表示圆点加实线; `yerr` 是每个点的纵向误差, `capsize` 控制误差棒端帽大小. 如果不需要误差棒, 用 `ax.plot(x, y, "o-")` 即可.

![数据折线图示例](../image/mpl_data_line.png)

### 柱状图

柱状图适合比较几个类别的统计量:

```python
import matplotlib.pyplot as plt

labels = ["0-0.5", "0.5-1.0", "1.0-1.5", "1.5-2.0"]
values = [320, 480, 910, 260]
errors = [18, 22, 30, 16]

fig, ax = plt.subplots(figsize=(6, 4))
ax.bar(labels, values, yerr=errors, capsize=4, color="tab:green", width=0.6)
ax.set_xlabel("Energy range (MeV)")
ax.set_ylabel("Counts")
ax.set_title("Counts by Energy Range")
ax.grid(axis="y", alpha=0.3)
fig.tight_layout()
fig.savefig("bar.png", dpi=200)
plt.show()
plt.close(fig)
```

`yerr` 与 `capsize` 的用法和 `errorbar()` 类似.

![柱状图示例](../image/mpl_bar.png)

### 散点图

散点图用于观察两个量的关系:

```python
import matplotlib.pyplot as plt
import numpy as np

rng = np.random.default_rng(2026)
x = rng.uniform(0.0, 2.0, 80)
y = 200.0 * np.exp(-0.5 * ((x - 1.2) / 0.4) ** 2) + rng.normal(0, 10, 80)

fig, ax = plt.subplots(figsize=(6, 4))
ax.scatter(x, y, s=25, color="tab:orange", alpha=0.8)
ax.set_xlabel("Energy (MeV)")
ax.set_ylabel("Counts")
ax.set_title("Energy Calibration")
ax.grid(alpha=0.3)
fig.tight_layout()
fig.savefig("scatter.png", dpi=200)
plt.show()
plt.close(fig)
```

`s` 是点的大小, `alpha` 是透明度.

![散点图示例](../image/mpl_scatter.png)

### 直方图

直方图把一维样本按区间统计频数:

```python
import matplotlib.pyplot as plt
import numpy as np

rng = np.random.default_rng(2026)
samples = rng.normal(1.2, 0.15, 2000)

fig, ax = plt.subplots(figsize=(6, 4))
ax.hist(samples, bins=30, color="tab:blue", edgecolor="white")
ax.set_xlabel("Energy (MeV)")
ax.set_ylabel("Counts")
ax.set_title("Energy Histogram")
fig.tight_layout()
fig.savefig("histogram.png", dpi=200)
plt.show()
plt.close(fig)
```

`bins` 是区间数; `density=True` 时纵轴变为概率密度; `histtype="step"` 可以只画轮廓.

![直方图示例](../image/mpl_histogram.png)

### 二维图像

`imshow()` 把二维数组显示为图像, 常用于热图, 二维分布与探测器图像:

```python
import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(-3.0, 3.0, 200)
y = np.linspace(-3.0, 3.0, 200)
xx, yy = np.meshgrid(x, y)
zz = np.exp(-0.5 * (xx**2 + yy**2))

fig, ax = plt.subplots(figsize=(6, 5))
image = ax.imshow(zz, origin="lower", extent=[-3, 3, -3, 3],
                  cmap="viridis", aspect="auto")
fig.colorbar(image, ax=ax, label="Intensity")
ax.set_xlabel("x")
ax.set_ylabel("y")
fig.tight_layout()
fig.savefig("image.png", dpi=200)
plt.show()
plt.close(fig)
```

- `origin="lower"` 让第 0 行显示在底部; 默认是 `"upper"`.
- `extent` 把像素下标映射到坐标范围.
- `aspect="auto"` 允许图像填充整个子图; `"equal"` 保持正方形像素.
- `fig.colorbar()` 显示颜色与数值的对应关系.
- `vmin` 与 `vmax` 可以固定颜色范围, 便于比较多张图.

![二维图像示例](../image/mpl_image.png)

常用的 colormap:

| cmap | 适用场景 |
| --- | --- |
| `viridis` | 默认连续数据 |
| `gray` | 灰度图 |
| `magma`, `inferno` | 高对比热图 |
| `RdBu_r` | 有正负偏差的发散数据 |

## 子图分配

多个子图通过 `plt.subplots()` 一次创建:

```python
import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(-3.0, 3.0, 200)
y = np.linspace(-3.0, 3.0, 200)
xx, yy = np.meshgrid(x, y)
zz = np.exp(-0.5 * (xx**2 + yy**2))

cmaps = ["viridis", "gray", "magma", "inferno"]
fig, axes = plt.subplots(2, 2, figsize=(9, 8), sharex=True, sharey=True,
                         constrained_layout=True)

for axes_item, cmap in zip(axes.flat, cmaps):
    image = axes_item.imshow(zz, origin="lower", extent=[-3, 3, -3, 3],
                             cmap=cmap, aspect="auto")
    axes_item.set_title(cmap)
    fig.colorbar(image, ax=axes_item, pad=0.04)

fig.suptitle("Colormap comparison")
fig.savefig("subplots.png", dpi=200)
plt.show()
plt.close(fig)
```

`axes` 是一个二维数组, 用 `axes[行, 列]` 访问每个子图; `axes.flat` 可以按行遍历所有子图. 上面的例子用同一个二维数组比较四种 `cmap`, 每个子图通过 `fig.colorbar()` 添加自己的颜色条. `sharex=True` 与 `sharey=True` 让四个子图共用坐标轴.

![2 x 2 子图与 colormap 对比](../image/mpl_subplots.png)

如果只创建一行或一列, 则 `axes` 是一维数组. `constrained_layout=True` 会自动为标题, 坐标标签与颜色条留出空间; 如果没有使用它, 也可以在绘图结束后调用 `fig.tight_layout()`.

## 图像保存

`fig.savefig()` 用于保存图像, 常用参数:

| 参数 | 含义 |
| --- | --- |
| `dpi` | 分辨率, 数值越大图像越清晰, 文件也越大 |
| `bbox_inches="tight"` | 裁剪多余白边 |
| `format` | 文件格式, 通常由扩展名推断 |
| `transparent=True` | 背景透明 |

PNG 适合位图与网页展示, PDF 与 SVG 是矢量格式, 适合论文与放大查看. 保存后可以用 `plt.show()` 显示图像, 再调用 `plt.close(fig)` 释放内存.

在服务器或无图形界面的环境中, 应使用 `Agg` 后端.

```python
import matplotlib
matplotlib.use("Agg")
```

这段代码要放在 `import matplotlib.pyplot as plt` 之前.

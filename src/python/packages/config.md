# 参数配置

## JSON

JSON 的语法接近 Python 的字典与列表:

| 类型 | 示例 |
| --- | --- |
| 对象 | `{"events": 2000000, "seed": 2026}` |
| 数组 | `[0.9, 1.5]` |
| 字符串 | `"Co-60"` |
| 数值 | `2000000`, `1.1732` |
| 布尔值 | `true`, `false` |
| 空值 | `null` |

一个配置文件可以写成:

```json
{
  "simulation": {
    "events": 2000000,
    "seed": 2026,
    "reference": "data/Co60_Spectrum.csv"
  },
  "analysis": {
    "smooth_window": 15,
    "prominence": 1000,
    "channel_range": [600, 850]
  },
  "output": {
    "hdf5": "output/co60_simulated.h5"
  }
}
```

读取与保存使用标准库 `json`:

```python
import json

with open("config.json", encoding="utf-8") as file:
    config = json.load(file)

print(config["simulation"]["events"])

config["simulation"]["events"] = 5000000
with open("config.json", "w", encoding="utf-8") as file:
    json.dump(config, file, indent=2, ensure_ascii=False)
```

`indent=2` 让输出带缩进, 便于人工阅读. `ensure_ascii=False` 让中文按原字符写入, 而不是转义成 `\uXXXX`.

标准 JSON 不支持注释, 键名必须使用双引号, 最后一项后面不能有逗号. 这些限制让 JSON 更适合程序交换, 不太适合手写复杂配置.

## YAML

YAML 用缩进表示层次, 支持注释, 可读性更好. 与前面的 JSON 等价的配置可以写成:

```yaml
# 模拟参数
simulation:
  events: 2000000
  seed: 2026
  reference: data/Co60_Spectrum.csv

# 分析参数
analysis:
  smooth_window: 15
  prominence: 1000
  channel_range:
    - 600
    - 850

output:
  hdf5: output/co60_simulated.h5
```

YAML 的基本规则:

- 用空格缩进, 不使用制表符.
- `键: 值` 表示一个键值对.
- `- 值` 表示列表中的一项.
- `#` 之后是注释.
- 列表也可以写成行内形式 `channel_range: [600, 850]`, 对象也可以写成 `{...}`.

可以使用第三方包 `pyyaml` 读取 YAML 文件:

```python
import yaml

with open("config.yaml", encoding="utf-8") as file:
    config = yaml.safe_load(file)

print(config["analysis"]["channel_range"])
```

应该使用 `yaml.safe_load()`, 而不是不带 `Loader` 参数的 `yaml.load()`. `safe_load()` 只构造基本类型, 不会执行任意 Python 对象, 更安全.

JSON 与 YAML 的对比:

| 特性 | JSON | YAML |
| --- | --- | --- |
| 注释 | 不支持 | 支持 |
| 可读性 | 一般 | 较好 |
| 语法严格程度 | 严格 | 较灵活 |
| 常见用途 | 程序接口, 数据交换 | 手写配置, 实验参数 |

# 环境准备

## 什么是 Python 包

Python 中的模块是一个 `.py` 文件, 包则是包含多个模块的目录. 一个典型的包可以写成:

```bash
mypackage/
├── __init__.py
├── utils.py
└── core.py
```

其中 `__init__.py` 用于标识这是一个包, 也可以在其中定义包的公共接口. 包的代码可以这样导入:

```python
from mypackage import core
from mypackage.core import foo
from mypackage import foo  # 需要在 __init__.py 中有声明
```

Python 自带的标准库 (例如 `math`, `json`, `csv` 等) 随解释器一起安装, 不需要额外下载. 标准库之外的工具, 例如 `numpy`, `matplotlib` 与 `h5py`, 称为第三方包. 它们通常发布在 [Python Package Index (PyPI)](https://pypi.org/) 上, 通过 `pip` 下载安装.

有的包需要依赖其他包, 例如安装 `matplotlib` 时, `pip` 会自动安装它依赖的 `numpy` 等包, 不需要逐个手动处理.

## 环境管理

### 全局环境与虚拟环境

Python 默认使用全局环境:
- 通过系统包管理器或 `pip` 直接安装的包, 会进入系统级的 `site-packages`;
- 使用 `pip install --user` 安装的包, 则进入用户目录下的 `~/.local/.../site-packages`.

二者都不属于某个具体项目, 而是整台机器或当前用户上的所有项目共享.

虚拟环境则是为项目单独创建的一套解释器与包目录. 它通常位于项目下的 `.venv/`, 其中的 `site-packages` 与其他项目完全隔离. 安装, 升级, 卸载包只影响当前环境, 删除 `.venv/` 即可清理.

全局环境与虚拟环境的对比如下:

| 对比项 | 全局环境 | 虚拟环境 |
| --- | --- | --- |
| 安装对象 | 系统或用户 | 项目 |
| 隔离性 | 所有项目共享 | 项目之间相互隔离 |
| 版本冲突 | 容易出现 | 基本可以避免 |
| 权限要求 | 系统目录一般需要管理员权限 | 通常无要求 |
| 复现性 | 依赖系统状态, 较差 | 可配合 `requirements.txt`, 较好 |
| 使用成本 | 无需激活, 最简单 | 需要创建与激活 |
| 清理方式 | 影响其他项目, 不宜随意删除 | 删除虚拟环境目录即可 |
| 适用场景 | 系统工具, 临时脚本 | 项目开发, 科研分析 |

#### 其他环境管理工具

- [Conda](https://www.anaconda.com/download): 同时管理 Python 包与非 Python 依赖, 适合科学计算.
- [uv](https://docs.astral.sh/uv/): 用 Rust 实现的包与环境管理工具, 兼容 `pip` 与 `venv` 的主要用法, 速度很快.
- Poetry, PDM: 侧重依赖解析与锁文件, 适合需要严格版本锁定的项目.

### 创建虚拟环境

在项目目录下执行:

```bash
python -m venv .venv
```

执行后会在当前目录下生成 `.venv/` 目录. 目录名可以自定义, 但 `.venv` 是比较常见的约定.

### 激活与退出

在 bash 中使用如下命令激活

```bash
source .venv/bin/activate
```

如果使用 fish, 激活脚本为:

```fish
source .venv/bin/activate.fish
```

激活后, 命令行提示符前会出现 `(.venv)`, 表示当前使用的是虚拟环境中的解释器. 建议先升级 `pip`:

```bash
python -m pip install --upgrade pip
```

可以用以下命令确认当前解释器:

```bash
which python
python -V
```

退出虚拟环境:

```bash
deactivate
```

虚拟环境与创建它的 Python 版本和路径有关, **不建议直接复制**到其他机器. 换机器后重新创建即可.

### 在 VS Code 中指定解释器

在 VS Code 中按 `Ctrl + Shift + P`, 选择 `Python: Select Interpreter`, 然后选择项目下的 `.venv/bin/python`. 这样编辑器中的代码补全, 静态检查与终端都会使用同一个环境.

## 安装 Python 包

### 基本安装

可以使用 `python -m pip` 或直接使用 `pip`:

```bash
python -m pip install numpy
```

一次安装多个包:

```bash
python -m pip install numpy matplotlib pandas h5py pyyaml tqdm scipy numba
```

安装完成后检查版本:

```bash
python -c "import numpy; print(numpy.__version__)"
```

也可以查看已安装的包:

```bash
python -m pip list
python -m pip show numpy
```

`pip show` 会显示版本, 安装位置, 依赖关系等信息.

### 指定版本

实际项目中通常需要固定版本, 避免不同时间安装到不兼容的新版本:

```bash
python -m pip install "numpy==2.0.0"
python -m pip install "numpy>=1.26"
python -m pip install "numpy~=2.0"
```

常见的版本约束:

| 写法 | 含义 |
| --- | --- |
| `==2.0.0` | 精确匹配 2.0.0 |
| `>=1.26` | 不低于 1.26 |
| `<=2.0` | 不高于 2.0 |
| `~=2.0` | 兼容 2.0, 允许 2.x 的更新 |

### `requirements.txt`

可以把项目依赖写进 `requirements.txt`:

```text
numpy>=1.26
matplotlib>=3.8
pandas>=2.0
h5py>=3.10
PyYAML>=6.0
tqdm>=4.66
scipy>=1.11
numba>=0.59
pylint>=3.0
```

在新环境中一条命令即可安装:

```bash
python -m pip install -r requirements.txt
```

需要把当前环境导出为依赖文件时, 可以使用:

```bash
python -m pip freeze > requirements.txt
```

`pip freeze` 会列出所有包及其精确版本, 适合记录已经验证过的环境.

### 升级与卸载

```bash
python -m pip install --upgrade numpy
python -m pip uninstall numpy
```

升级前应先确认代码兼容新版本. 对于教学或生产环境, 更稳妥的做法是修改 `requirements.txt` 中的版本约束, 再重新安装.

### 使用国内镜像

如果访问 PyPI 较慢, 可以临时使用国内镜像:

```bash
python -m pip install -i https://pypi.tuna.tsinghua.edu.cn/simple numpy
```

也可以为当前用户设置默认镜像:

```bash
python -m pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

设置后, 后续 `pip install` 会默认使用该镜像. 镜像只影响下载地址, 包的内容与 PyPI 一致.

# Origin 参考图复现与科研绘图技能

**Origin Reference Reproduction** 是一个面向 Codex 的科研绘图技能：根据参考图和源数据，在本机 Origin 中创建可继续编辑的图件，也可以修改已有 OPJU 的坐标轴样式。

适合论文配图复现、已有图件美化，以及多张科研图的样式统一。交付内容包括原生 OPJU 项目与 PNG、PDF、TIF 导出文件。

[下载技能安装包](https://github.com/Huabuyudeqiu/origin-reference-reproduction/raw/refs/heads/main/origin-reference-reproduction-public.zip) · [EditaPlot 运行时](https://github.com/hang-jin/editaplot) · [版权声明](LICENSE)

**版权状态：保留所有权利，暂不授予开源许可。** 除适用法律或托管平台条款允许的情形外，使用、修改、分发或商用前请先取得版权所有者书面授权。以下安装与操作说明不构成授权。

## 功能与默认样式

| 功能 | 说明 |
| --- | --- |
| 参考图复现 | 分析参考图的面板、曲线、颜色、符号、坐标、图例与文字布局，使用核对后的源数据构建原生 Origin 对象。 |
| 已有项目改图 | 以当前保存的 OPJU 为依据，另存修改结果；轴样式修改保留数据、尺度、曲线、文字和布局。 |
| 统一科研图样式 | 默认可见刻度向内、四边框；版式优化任务采用紧凑多面板、清晰文字与 `(a)` 形式子图标识。 |
| 保存与回读核验 | 保存 OPJU 后重新打开，核对原生数据和图形对象，再导出并逐图检查。 |
| 来源追溯 | 支持组合计划校验、源文件哈希与输出验证记录。 |

当前任务中用户明确指定的语言、配色、字号和布局优先。**只要求修改刻度或边框时，不额外重排已有布局。**

通用 `render` 工具支持普通二维递增线性坐标下的线、散点及二者组合；`restyle` 只处理轴样式。其他图型、特殊坐标、自动排版与文字避让需要助手按工作流另行实现和验证。

## 使用前准备

- 实体 Windows 10/11 x64 电脑。
- 已安装并获得授权的 Origin / OriginPro。历史验证环境为 Origin 2024b；其他版本需在本机验证。
- 支持加载 `SKILL.md` 的 Codex 环境。
- 兼容的外部 Python、`originpro` / `OriginExt`，以及完整的 **EditaPlot 运行时**。

**安装技能与安装绘图运行时是两个步骤。** 本项目的实际绘图命令调用 EditaPlot 的实例隔离、执行上下文、任务队列、导出与几何核验模块；只安装 `originpro` 不足以运行。Origin 安装程序和商业许可证不包含在本项目中。

## 安装说明

### 方法一：让 Codex 帮你安装

把下面这段话复制到 Codex：

```text
请帮我安装 Origin 参考图复现技能。
仓库：https://github.com/Huabuyudeqiu/origin-reference-reproduction
请下载仓库中的 origin-reference-reproduction-public.zip，完整解压，
进入包含 SKILL.md 和 install.ps1 的 origin-reference-reproduction 文件夹，
运行 install.ps1。保留已有技能中的个人修改，目标已存在时先报告。
检查本机 Origin、Python 和 EditaPlot 运行时；若缺少 EditaPlot，
请按 https://github.com/hang-jin/editaplot 的说明获取完整仓库，
复用已有兼容 Python，运行 setup 和 doctor。
需要安装 Python 时先问我，不要安装或修改 Origin，不要修改注册表或 DCOM。
最后用中文告诉我技能安装位置，以及实际绘图环境是否已验证。
```

### 方法二：手动下载安装包

1. 点击页面顶部的“下载技能安装包”，保存 `origin-reference-reproduction-public.zip`。
2. 完整解压压缩包，进入其中的 `origin-reference-reproduction` 文件夹。
3. 在这个文件夹中打开 PowerShell，运行：

```powershell
./install.ps1
```

默认安装位置：

- 已设置 `CODEX_HOME`：`$CODEX_HOME/skills/origin-reference-reproduction`。
- 未设置 `CODEX_HOME`：`$HOME/.codex/skills/origin-reference-reproduction`。

目标已存在时安装器会停止。请保留并比较原有修改；也可以用 `-Destination` 安装到一个新的目录，再按所用助手的技能发现规则配置该目录：

```powershell
./install.ps1 -Destination "D:/MySkills/origin-reference-reproduction"
```

重启或重新加载 Codex，使其发现技能。不要只复制 `SKILL.md`，其余脚本、引用文档与合成示例也需要保留。

**本仓库当前以技能 ZIP 包发布。** 使用 Git 克隆或 GitHub 的“Download ZIP”下载整个仓库后，仍需解压里面的 `origin-reference-reproduction-public.zip`，才能找到 `install.ps1`。

### 配置 EditaPlot 绘图运行时

按照 [EditaPlot 官方仓库](https://github.com/hang-jin/editaplot) 的说明获取并保留完整项目，在它的根目录运行：

```powershell
./editaplot.cmd setup
./editaplot.cmd doctor
```

在包含 `origin-reference.cmd` 的技能文件夹运行绘图命令时，如果运行时不在默认位置，可在当前 PowerShell 会话中配置：

```powershell
$env:EDITAPLOT_RUNTIME = "D:/Tools/editaplot/runtime"
$env:EDITAPLOT_PYTHON = "D:/Tools/editaplot/runtime/.editaplot-venv/Scripts/python.exe"
```

将示例路径替换为本机实际位置。启动器默认查找 `%USERPROFILE%/editaplot/runtime`。新机器还需要完成隔离小样、保存重开和导出检查；`doctor` 或离线测试通过本身不代表 Origin 已成功绘图。

## 使用示例：直接复制给 Codex

### 1. 根据参考图与 Excel / CSV 复现

提供参考图片、原始数据表；必要时补充论文图题、列含义、单位和分组。

```text
使用 $origin-reference-reproduction。
请根据我提供的参考图和 Excel 数据，在 Origin 中复现为原生可编辑图。
先核对每个面板对应的数据列、单位、分组和误差含义；不清楚的地方再问我。
采用参考图的布局与视觉编码，不复制参考图中的实验数值。
默认可见刻度向内、四边框，子图标识为 (a)、(b)。
交付 OPJU、PNG、PDF、TIF，并完成保存重开、对象核验和逐图检查。
```

### 2. 只修改已有 OPJU 的刻度与边框

```text
使用 $origin-reference-reproduction。
请检查 D:/project/edited.opju，
只把所有可见刻度改为向内，并补齐四边框。
保留我的数据、曲线、文字、尺度和布局，不额外调整面板间距。
另存到新的输出目录，并在保存重开后核对。
```

### 3. 批量统一多张图的版式

```text
使用 $origin-reference-reproduction。
请统一这个 OPJU 中图2到图10的样式，保留我已经完成的修改。
可见刻度向内、四边框；缩小过大的面板间距。
按最终论文图宽检查文字大小，统一已有子图标识为 (a)、(b) 等形式。
不要改变数据或坐标尺度；记录必要的布局和标注位置变化。
另存新版 OPJU，并逐图导出检查。
```

### 4. 只处理指定图件

```text
使用 $origin-reference-reproduction。
只修改这个 OPJU 中短名为 Graph3 和 Graph4 的图，
将刻度改为向内并补齐四边框。
其余图件保持原状，保留整个项目，另存并核验。
```

### 5. 只有参考图片，先分析复现方案

```text
使用 $origin-reference-reproduction。
我目前只有参考图片，请先分析布局、图型、坐标、颜色和标注，
告诉我还需要哪些源数据才能在 Origin 中复现。
先不要生成或猜测实验数值。
```

## 命令行示例

在包含 `origin-reference.cmd` 的技能文件夹中执行；绘图命令需要已配置的 EditaPlot 环境：

```powershell
# 校验明确标记为合成数据的示例计划；不启动 Origin
./origin-reference.cmd validate-plan ./assets/composition.example.json

# 计算计划指纹；不启动 Origin
./origin-reference.cmd fingerprint ./assets/composition.example.json

# 修改全部普通二维图层的轴样式
./origin-reference.cmd restyle "D:/project/edited.opju" --output-dir "D:/project/axis_revision"

# 仅修改指定短名的图件
./origin-reference.cmd restyle "D:/project/edited.opju" --output-dir "D:/project/selected_revision" --graph "Graph3" --graph "Graph4"

# 使用已确认且指纹匹配的真实任务计划构图
./origin-reference.cmd render "D:/project/composition.json" --output-dir "D:/project/origin_run"
```

输出目录必须不存在或为空；脚本不覆盖原 OPJU。`render` 的计划格式、来源清单和确认记录见解压后的 `references/composition-plan.md`。

没有 EditaPlot 时，两个离线命令也可以用已有 Python 直接执行：

```powershell
python -B scripts/origin_reference.py validate-plan assets/composition.example.json
python -B scripts/origin_reference.py fingerprint assets/composition.example.json
python -B scripts/test_origin_reference.py
```

## 交付与能力边界

完整交付流程：**保存 OPJU → 重开该文件 → 回读原生对象 → 导出 PNG/PDF/TIF → 逐图看图**。

- OPJU 中的工作表、图层、曲线和文字应可继续编辑；把截图放进 Origin 不算原生复现。
- 通用工具不自动执行统计分析、OCR 或所有图型的智能排版。
- `restyle` 不自动移动文字、压缩面板、放大字号或改子图标识。
- 输出报告中的 `visual_qa` 初始为 `pending`，需要实际看图后才能作出通过结论。
- 只有参考图片时，不能声称恢复了原始实验数据；如需数字化近似，须明确说明来源与误差。
- 安装包包含明确标记的合成示例，不包含私人论文、真实实验数据或个人 Origin 项目。
- 公开整理时 8 项离线行为测试通过；这不等于在所有机器、Origin 版本和图型上均已验证。

## 安装包内容

```text
origin-reference-reproduction/
├─ SKILL.md
├─ install.ps1
├─ origin-reference.cmd
├─ LICENSE
├─ agents/openai.yaml
├─ assets/composition.example.json
├─ references/
│  ├─ workflow.md
│  ├─ origin-operations.md
│  ├─ composition-plan.md
│  └─ validated-scope.md
└─ scripts/
   ├─ origin_reference.py
   └─ test_origin_reference.py
```

## 许可证与依赖致谢

本项目当前**保留所有权利，暂不授予开源许可**，详见 [版权声明](LICENSE)，安装包内也包含同一声明。除适用法律或托管平台条款允许的情形外，使用、修改、分发或商用前须取得版权所有者书面授权。公开展示本身不构成授权。

本次声明适用于此后按该声明发布的版本；此前按 MIT 发布的历史版本仍适用原许可，不作追溯撤销。此前的 MIT 安装包对应提交为 `fc6251420b0df9c02dbc674063e69add1fda9c3c`。

实际绘图依赖 [EditaPlot](https://github.com/hang-jin/editaplot)，该项目适用其自己的许可证。Origin / OriginPro 是 OriginLab 的商业软件，其商标和许可属于各自权利人。本项目与 OriginLab 无隶属或官方背书关系。

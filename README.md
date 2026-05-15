# DrugDosingCal
Tkinter desktop app for lab animal drug/solution preparation and dosing calculations (Python) | 实验动物配药与给药体积计算小工具（Python / Tkinter），可配合 PyInstaller 打包为 Windows 可执行文件。

来源说明：本人根据自身实验需求，使用vibe coding得到，希望对你有用~（除本行外，所有内容均由AI生成）

<img width="832" height="1275" alt="image" src="https://github.com/user-attachments/assets/6a9ca7d3-984a-4f39-958c-ad630c6dec8f" />

# 使用手册

**软件名称：** Drug preparation  
**版本：** v20260514-Penny  
**程序文件：** `DrugDosingCalculator.py` / `DrugDosingCalculator.exe`

---

## 1. 软件简介

Drug Dosing Calculator（药物配制计算器）是一款用于小鼠给药实验的桌面工具，可帮助您：

- 根据目标剂量和母液信息，计算工作液配方（取母液体积、加生理盐水体积等）
- 按每只小鼠的实际体重，计算个体注射体积
- 将参数、配方结果和小鼠数据复制到剪贴板，或导出为 Excel 报告

适用于腹腔注射、尾静脉注射等需按体重给药的场景。

---

## 2. 启动方式

### 方式一：直接运行 exe（推荐）

1. 打开文件夹 `dist`
2. 双击 `DrugDosingCalculator.exe`
3. 无需安装 Python，可在 Windows 10/11 上独立运行

### 方式二：运行 Python 源码

需已安装 Python 3.10 及以上，并安装依赖：

```bash
pip install pandas openpyxl
python DrugDosingCalculator.py
```

---

## 3. 界面说明

软件界面自上而下分为四个区域：

| 区域 | 说明 |
|------|------|
| **标题栏** | 显示软件名称与版本号 |
| **PARAMETERS** | 输入实验参数 |
| **RECIPE RESULT** | 显示配方计算结果 |
| **INDIVIDUAL WEIGHING** | 录入各小鼠体重并生成注射体积表 |

右侧滚动条可上下浏览全部内容；鼠标滚轮在界面内可滚动页面。

---

## 4. 参数说明

在 **PARAMETERS** 灰色框中填写以下字段：

| 字段 | 说明 | 默认值 / 备注 |
|------|------|----------------|
| **Drug Name** | 药物名称 | 选填，用于导出文件名 |
| **Molecular Weight (g/mol)** | 分子量 | 必填，须 > 0 |
| **Stock Conc. (mM)** | 母液摩尔浓度 | 必填，须 > 0 |
| **Stock solvent DMSO (vol %, blank = 100)** | 母液中 DMSO 体积占比 | 留空视为 100%；范围 0–100 |
| **Target Dose (mg/kg)** | 目标给药剂量 | 必填，须 ≥ 0 |
| **Vol. for 30g Mouse (uL)** | 30 g 标准小鼠的注射体积（μL） | 默认 **300** |
| **Number of Mice** | 实验小鼠只数 | 必填，整数，须 ≥ 1 |
| **Volume overage (%, vs nominal total vol.)** | 配制液体积冗余百分比 | 默认 **20**（即在理论总量基础上多配 20%） |

填写完成后，点击 **Calculate Recipe**（浅蓝色按钮）进行计算。

---

## 5. 标准操作流程

建议按以下顺序操作：

```
填写参数 → Calculate Recipe → 查看配方结果 → 逐只录入体重 → Copy / Save
```

### 步骤 1：填写并计算配方

1. 在 PARAMETERS 区域输入全部参数
2. 点击 **Calculate Recipe**
3. 在 **RECIPE RESULT** 区域查看结果，包括：
   - 配制工作液浓度（mg/mL 与 mM）
   - 体积冗余比例
   - 需吸取的母液体积（μL，向上取整至 10 μL）
   - 需加入的生理盐水体积（mL）
   - 最终溶液中 DMSO 占比（≤ 10% 显示 Pass，> 10% 显示 High!）

> **注意：** 修改参数后需重新点击 Calculate Recipe，后续体重计算与导出才会使用最新配方。

### 步骤 2：录入小鼠体重

1. 在 **INDIVIDUAL WEIGHING** 区域的输入框中输入体重（单位：克）
2. 点击 **Submit**，或按 **Enter** / **空格键** 提交
3. 表格中自动显示 ID、体重和对应的注射体积（μL）

**注射体积计算公式：**

```
注射体积 (μL) = (实际体重 g ÷ 30) × Vol. for 30g Mouse (μL)
```

例如：标准体积为 300 μL 时，一只 27 g 的小鼠注射体积为  
`(27 ÷ 30) × 300 = 270 μL`。

### 步骤 3：删除错误记录

- 在表格中选中一行或多行
- 点击 **Remove selected**，或按键盘 **Delete** 键
- 删除后 ID 会自动重新编号

### 步骤 4：复制或保存报告

| 按钮 | 功能 | 前提条件 |
|------|------|----------|
| **Copy Recipe**（深蓝色） | 将完整报告复制到剪贴板 | 须先完成 Calculate Recipe |
| **Save**（深蓝色） | 导出 Excel 报告（.xlsx） | 须先完成 Calculate Recipe，且至少录入一只小鼠 |

---

## 6. 配方计算原理（简要）

软件内部按以下逻辑计算：

1. **母液质量浓度：**  
   `Stock (mg/mL) = Stock Conc. (mM) × 分子量 ÷ 1000`

2. **工作液质量浓度：**  
   `Work conc (mg/mL) = (Target Dose × 0.03) ÷ (Vol. for 30g / 1000)`  
   （0.03 对应 30 g 标准体重）

3. **总配制体积（含冗余）：**  
   `Total (mL) = 小鼠只数 × (Vol. for 30g / 1000) × (1 + 冗余% / 100)`

4. **母液吸取量：** 按理论用量计算后，**向上取整至 10 μL 的整数倍**

5. **生理盐水：** `实际总体积 − 母液体积`

6. **最终 DMSO 占比：** 根据母液中 DMSO 比例折算到最终工作液

---

## 7. Copy Recipe 与 Save 的内容

两者包含的数据结构一致（Copy 为制表符分隔文本，Save 为 Excel 文件）：

**第一部分 — 输入参数（Inputs）**

- 全部 PARAMETERS 字段及其当前值

**第二部分 — 配方结果（Recipe / outputs）**

- 体积冗余、母液 DMSO 比例
- 配制浓度（mg/mL、mM）
- 取母液体积、加生理盐水体积
- 最终 DMSO 占比

**第三部分 — 小鼠数据（Mice data，如有）**

| 列名 | 说明 |
|------|------|
| ID | 序号 |
| Weight (g) | 体重 |
| Inj. Vol (uL) | 注射体积 |

Copy 后可直接粘贴到 Excel，列会自动对齐。

---

## 8. Save 导出说明

点击 **Save** 后：

1. 弹出文件保存对话框
2. 默认文件名格式：  
   `YYYYMMDD-药物名-剂量mg-kg-Nmice.xlsx`  
   示例：`20260515-compound-a-10mg-kg-8mice.xlsx`
3. 选择保存位置后确认
4. 成功后会提示保存路径

Excel 文件包含一个 **Report** 工作表，字体为 Arial 11。

---

## 9. 快捷键与操作技巧

| 操作 | 方式 |
|------|------|
| 提交体重 | Enter 或 空格键 |
| 删除选中小鼠 | Delete 键 |
| 滚动页面 | 鼠标滚轮 |
| 多选表格行 | Ctrl + 点击（多行）；Shift + 点击（连续范围） |

---

## 10. 常见问题

### Q：点击 Calculate Recipe 后提示 Input Error？

请检查：

- 分子量、母液浓度、30 g 体积是否为正数
- 小鼠只数是否为 ≥ 1 的整数
- 所有数字字段是否填写完整且格式正确
- 冗余百分比是否在 0–500 之间
- DMSO 占比是否在 0–100 之间

### Q：Copy Recipe 没有内容？

须先成功点击 **Calculate Recipe**。Copy 不强制要求录入小鼠体重；若已录入，会一并复制小鼠数据。

### Q：Save 按钮无法保存？

须同时满足：

1. 已点击 **Calculate Recipe**
2. 表格中至少有一只小鼠的体重记录

### Q：修改了 Vol. for 30g Mouse 后，已有小鼠体积不对？

重新点击 **Calculate Recipe** 后，新录入的小鼠会使用新体积标准。已录入小鼠的体积在删除后重新录入时会按新标准计算；删除操作后重新编号时也会刷新体积。

### Q：DMSO 显示 High! 怎么办？

表示最终工作液中 DMSO 体积占比超过 10%。可考虑：降低母液 DMSO 比例、调整给药剂量/注射体积，或换用更低 DMSO 比例的母液。具体方案请结合实验方案判断。

### Q：exe 文件较大？

因打包时包含 pandas 等科学计算库，体积约 100 MB 属正常现象，不影响使用。

---

## 11. 文件清单

| 文件 / 文件夹 | 说明 |
|---------------|------|
| `DrugDosingCalculator.py` | Python 源代码 |
| `dist/DrugDosingCalculator.exe` | 可执行程序（分发用） |
| `使用手册.md` | 本手册 |
| `DrugDosingCalculator.spec` | 打包配置文件（开发者用） |
| `build/` | 打包临时文件，可删除 |

---

## 12. 免责声明

本软件仅作为实验辅助计算工具，计算结果供参考。实际给药配制与注射请遵循实验室 SOP、动物伦理规范及药物安全数据表（SDS）。使用前请由实验人员核对关键参数与结果。

---


# 柑橘 / 草莓冷链品质数字孪生 V1.0

**Cold Chain Quality Digital Twin for Citrus & Strawberry**

物理基数字孪生原型：热传递（多区域）+ 呼吸热 + 品质动力学 + 质量损失 + 剩余货架期 + **场景驱动包装智能建议**。

纯前端 Web 可交互运行，配套 Python 算法原型与方程说明。

---

## 版本

**V1.0** — 2026-12-03

### 主要能力

| 模块 | 说明 |
|------|------|
| 多区域热模型 | 表层温度 $T_s$ + 核心温度 $T_c$ |
| 包装通风率 | 开孔比例 → 对流换热系数 $h$ → 热时间常数 $\tau$ |
| 呼吸热 | Q10 温度依赖 |
| 品质衰减 | 一阶动力学 + Q10，加权温度驱动 |
| 质量损失 | 温度 + 相对湿度驱动的累计失水 |
| 剩余货架期 RSL | 由当前品质反推 |
| CSV 回放 | 上传真实温度日志进行仿真 |
| **包装智能建议** | 根据运输场景 + 果实类型给出主推/备选包装、推荐通风率与多区域建议 |

---

## 文件说明

| 文件 | 说明 |
|------|------|
| `cold_chain_digital_twin.html` | **主程序**：浏览器直接打开即可使用的交互页面 |
| `cold_chain_dt_prototype.py` | Python 算法原型（可批量仿真、出图、验证） |
| `cold_chain_digital_twin_equations.md` | 简化控制方程与关键参数说明 |
| `example_temp_log.csv` | 示例温度日志（断链场景），可用于 Web 上传测试 |
| `dt_*.png` | 各场景仿真结果图（草莓 / 柑橘 × 良好 / 断链 / 波动） |
| `OPERATION_MANUAL.md` | 操作手册（本仓库详细使用说明） |
| `VERSION` | 版本标识 |

---

## 快速开始

### 1. Web 交互版（推荐）

1. 下载或克隆本仓库
2. 用浏览器（Chrome / Edge / Firefox）直接打开 `cold_chain_digital_twin.html`
3. 无需安装服务器或依赖

### 2. Python 原型

```bash
python cold_chain_dt_prototype.py
```

会输出各场景最终品质、RSL、质量损失，并重新生成 `dt_*.png` 图。

---

## 操作手册

完整步骤、参数含义、包装建议逻辑、常见问题见：

**[OPERATION_MANUAL.md](./OPERATION_MANUAL.md)**

---

## 技术概要

- 热模型：集总 / 两区域（表层–核心）+ 呼吸热
- 品质：$ \mathrm{d}A/\mathrm{d}t = -k(T) A $，$ k \propto Q_{10}^{(T-T_{\mathrm{ref}})/10} $
- 通风映射：经验饱和曲线，约 7% 开孔为拐点
- 包装建议：规则引擎（场景 × 果实 × 时长 × 温度风险）匹配材料库（EPS / PU / VIP / 周转箱+内衬 等）

详细方程见 `cold_chain_digital_twin_equations.md`。

---

## 许可与声明

本项目为研究与教学演示原型。参数来自文献典型范围，实际应用需结合具体品种、包装实测与法规要求进行标定。不构成商业冷链决策的唯一依据。

---

**V1.0** · 柑橘/草莓冷链品质数字孪生

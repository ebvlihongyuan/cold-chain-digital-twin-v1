# 柑橘 / 草莓冷链品质数字孪生 —— 简化控制方程与关键参数（v2 增强版）

## 1. 模型定位

单果实（或等效箱内平均）物理基数字孪生，面向交互 Web 演示。

**已实现能力：**
- 包装通风率 → 对流换热系数 $h$ → 热时间常数 $\tau$ 的映射
- 多区域热模型（表层 $T_s$ + 核心 $T_c$）
- 呼吸热、品质衰减、质量损失、剩余货架期（RSL）
- 支持预设场景与真实 CSV 温度日志回放
- **场景驱动包装智能建议**（短途电商 / 区域 / 长途出口 / 夏季高温 / 可循环 / 高断链风险）
  - 根据果实类型、运输时长、温度风险匹配包装材料库（EPS、PU、VIP、塑料周转箱+内衬、铝箔复合纸箱等）
  - 输出主推/备选包装、推荐通风率、是否启用多区域，并可一键应用到仿真参数

---

## 2. 控制方程

### 2.1 包装通风率对 $h$ 与 $\tau$ 的影响

通风开孔面积比例 $r_v$（0～0.12）：

$$
h(r_v) = h_{\rm base} \cdot \bigl(0.55 + 0.90 \cdot (1 - e^{-2.8\, r_v / 0.07})\bigr)
$$

$$
\tau(r_v) = \frac{\tau_{\rm base}}{h_{\rm mult}(r_v)}
$$

- 通风 < 3%：冷却慢
- ~7%：拐点，继续增大收益递减
- > 10%：接近饱和

### 2.2 多区域热模型（表层 + 核心）

**表层：**

$$
\frac{dT_s}{dt} = \frac{1}{\tau}(T_a - T_s) + \frac{Q_{\rm resp}(T_s)}{\rho\, c_p}
$$

**核心：**

$$
\frac{dT_c}{dt} = \frac{1}{\tau_{\rm core}}(T_s - T_c), \qquad \tau_{\rm core} = \tau \cdot f_{\rm core}
$$

- 草莓 $f_{\rm core} \approx 1.8$
- 柑橘 $f_{\rm core} \approx 3.0$

### 2.3 呼吸热

$$
Q_{\rm resp}(T) = Q_0 \cdot Q_{10,{\rm resp}}^{(T - T_{\rm ref,resp})/10}
$$

### 2.4 品质动力学

$$
T_{\rm qual} = w_s T_s + (1-w_s) T_c
$$

$$
\frac{dA}{dt} = -k(T_{\rm qual})\, A, \qquad k(T) = k_{\rm ref} \cdot Q_{10}^{(T - T_{\rm ref})/10}
$$

### 2.5 剩余货架期与质量损失

详见本地完整版与 Web 界面说明。参数表见草莓/柑橘典型值（$\tau_{base}$、Q10、货架期、失水率、$f_{core}$）。

---

## 文件说明

| 文件 | 说明 |
|------|------|
| `cold_chain_dt_prototype.py` | Python 增强算法原型 |
| `cold_chain_digital_twin.html` | 纯前端交互页面 |
| `example_temp_log.csv` | 示例温度日志 |
| `OPERATION_MANUAL.md` | 操作手册 |

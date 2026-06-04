---
theme: academic
background: https://cover.sli.dev
title: 如何用四维矢量来解决狭义相对论问题
slug: STR-Four-Vector
date: 2025-07-22
info: |
  ## 狭义相对论四维矢量方法
  基础的时空与碰撞变换
  物理竞赛学习参考资料
coverAuthor: pi-dal
coverAuthorUrl: https://github.com/pi-dal
coverDate: 2025-07-22
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
colorSchema: auto
canvasWidth: 980
fonts:
  sans: Noto Sans SC
  serif: Noto Serif SC
  mono: Fira Code
highlighter: shiki
lineNumbers: false
themeConfig:
  paginationX: r
  paginationY: t
  paginationPagesDisabled: [1]
---

# <span class="text-3xl">如何用四维矢量来解决狭义相对论问题</span>

<div class="mt-6 text-sm tracking-widest text-gray-400 uppercase">
  物理竞赛学习参考资料
</div>

<div class="mt-2 text-base text-gray-400/70 font-light">
  一个关于四维矢量方法的入门介绍
</div>

<br>

<Pagination classNames="opacity-0" />

---

# 目录

<div style="columns: 2; column-gap: 2rem;">

- 核心要点
- 总览
- 理论基础
- 为什么要使用四维矢量
- 闵可夫斯基的洞见
- 构造第一组四维矢量
- 洛伦兹变换 — 一般形式
- 洛伦兹变换 — 确定系数
- 基础四维矢量
- 四维矢量关系
- 洛伦兹协变性的数学基础
- 协变性条件的物理意义
- 能量-动量关系
- 相对论多普勒效应
- 粒子碰撞湮灭产生光子
- 光照射粒子产生新粒子
- 完全非弹性碰撞
- 完全弹性碰撞
- 康普顿散射
- 逆康普顿散射
- 实战举例：粒子衰变
- 方法论总结
- 思考与总结

</div>

---

<div class="absolute top-4 right-4 text-xs tracking-widest text-gray-400/70 uppercase border border-gray-200/30 px-2 py-0.5">
  核心要点
</div>

# 总览

- 🔬 **理论基础** — 四维矢量 · 洛伦兹协变性 · 能量-动量关系 · 闵可夫斯基时空
- ⚡ **物理应用** — 碰撞散射 · 康普顿效应 · 粒子产生湮灭 · 多普勒效应
- 💭 **学习价值** — 优雅解题 · 物理洞察 · 竞赛实用 · 统一框架

<br>
<br>

> 狭义相对论本质上就是洛伦兹群的不变式的理论

---
layout: two-cols
transition: slide-up
---

<div class="absolute top-4 right-4 text-xs tracking-widest text-gray-400/70 uppercase border border-gray-200/30 px-2 py-0.5">
  理论基础
</div>

# 为什么要使用四维矢量

::left::

在学习 STR 的时候，我时常会为各种场景的"本征"状态而烦恼。

**问题根源**：我们脑中对时间、空间的理解建立在经典的**伽利略时空**，但在爱因斯坦的狭义相对论中时空并不是独立的。

::right::

**狭义相对论的两个公设：**

1. **光速不变原理** — 真空中的光速在所有惯性参考系中都是同一个常数
2. **相对性原理** — 物理定律在所有惯性参考系中的形式都相同

由以上两公设出发，考虑光在真空中的传播：

$$
x^2 + y^2 + z^2 - c^2 t^2 = 0
$$

这个等式暗示：时间和空间并非独立，它们以一种新的几何结构统一在一起 — **闵可夫斯基时空**（使用虚数时间坐标 $ict$ 将三维空间和一维时间统一）。

---
layout: center
class: text-center
zoom: 0.85
---

# 闵可夫斯基的洞见

> 空间和时间本身并不存在，存在的只是某种将两者统一起来的结构。
>
> — 赫尔曼·闵可夫斯基

---
---

# 构造第一组四维矢量

由 $x^2+y^2+z^2-c^2t^2=0$ 出发，构造**位置-时间四维矢量**：

$$
X_\mu = \begin{pmatrix}
x \\ y \\ z \\ ict
\end{pmatrix}
$$

- 三个空间坐标 $(x, y, z)$
- 虚时间坐标 $ict$
- 对光信号，模长 $|X|^2 = 0$ 在任何参考系中恒成立

**核心思想：**

$$
\text{物理问题} \xrightarrow{\text{四维矢量}} \text{几何问题}
$$

狭义相对论本质上就是**洛伦兹群的不变式的理论**。

---

# 洛伦兹变换 — 一般形式

设 $S'$ 系沿 $x$ 方向以速度 $v$ 相对 $S$ 运动，一般线性变换为：

$$
\begin{pmatrix}
x' \\ y' \\ z' \\ ict'
\end{pmatrix}
=
\begin{pmatrix}
a_{11} & a_{12} & a_{13} & a_{14} \\
a_{21} & a_{22} & a_{23} & a_{24} \\
a_{31} & a_{32} & a_{33} & a_{34} \\
a_{41} & a_{42} & a_{43} & a_{44}
\end{pmatrix}
\begin{pmatrix}
x \\ y \\ z \\ ict
\end{pmatrix}
$$

**约束条件：** 坐标原点 $O'$ 在 $S$ 系中运动 $x = vt$，在 $S'$ 系中 $x' = 0$

代入得系数关系：$a_{11}v + a_{14}=0,\; a_{21}v + a_{24}=0,\; a_{31}v + a_{34}=0$

```mermaid {theme: 'neutral', scale: 0.7}
sequenceDiagram
    participant S as S 系
    participant S_prime as S' 系 (v 运动)
    S->>S_prime: 坐标变换 x → x'
    Note over S,S_prime: 光速不变: c 在 S 和 S' 中相同
    S_prime-->>S: 逆变换 x' → x
    Note over S,S_prime: 相对性原理: 物理定律形式相同
```

---

# 洛伦兹变换 — 确定系数

令 $a_{44} = \gamma$，由各向同性可设非对角空间项为零。代入不变式：

$$
x'^2+y'^2+z'^2-c^2t'^2 = x^2+y^2+z^2-c^2t^2
$$

解得：

$$
\gamma = \frac{1}{\sqrt{1-\beta^2}},\quad a_{41} = \frac{\gamma v}{c^2},\quad \beta = \frac{v}{c}
$$

**变换矩阵：**

<div class="my-5 py-3 px-5 border border-gray-200/50">

$$
L = \begin{pmatrix}
\gamma & 0 & 0 & i\gamma\beta \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & 0 \\
-i\gamma\beta & 0 & 0 & \gamma
\end{pmatrix},\qquad
\gamma = \frac{1}{\sqrt{1-\beta^2}},\;\; \beta = \frac{v}{c}
$$

<p class="text-xs text-gray-400 text-center mt-2" v-mark.underline>洛伦兹变换矩阵</p>

</div>

---

# 基础四维矢量

除了位置-时间四维矢量，还有以下常见的四维矢量：

1. **四维波矢**：$\displaystyle k_\mu = (k_x, k_y, k_z, i\frac{\omega}{c})$，由 $kr-\omega t=0$ 的光程不变理解

2. **四维电流密度**：$\displaystyle j_\mu = (j_x, j_y, j_z, ic\rho)$，由电荷守恒 $\nabla\cdot\boldsymbol{j} + \partial\rho/\partial t = 0$ 理解

3. **四维动量**：$\displaystyle p_\mu = (p_x, p_y, p_z, i\frac{W}{c})$，$W$ 为总能量

<div>

| 物理量 | 表达式 |
|:---|:---|
| 四维速度 | $\displaystyle U_\mu = \frac{dx_\mu}{d\tau} = \gamma(\boldsymbol{u}, ic)$ |
| 四维动量 | $p_\mu = mU_\mu$ |
| 四维电流 | $j_\mu = \rho_0 U_\mu$ |

</div>

---
zoom: 0.85
---

# 四维矢量关系

```mermaid {theme: 'neutral', scale: 0.85}
flowchart LR
    X["$X_\mu$"] -->|"$d/d\tau$"| U["$U_\mu$"]
    U -->|"$\times m$"| P["$P_\mu$"]
    U -->|"$\times \rho_0$"| J["$J_\mu$"]
    style X fill:#f9f9f9,stroke:#999,stroke-width:1
    style U fill:#f9f9f9,stroke:#999,stroke-width:1
    style P fill:#f0f4ff,stroke:#666,stroke-width:1
    style J fill:#f0f4ff,stroke:#666,stroke-width:1
```

---
layout: two-cols
transition: slide-up
---

<div class="absolute top-4 right-4 text-xs tracking-widest text-gray-400/70 uppercase border border-gray-200/30 px-2 py-0.5">
  协变性原理
</div>

# 洛伦兹协变性的数学基础

::left::

**四维内积定义：**

$$
X \circ Y = xx' + yy' + zz' - c^2 tt'
$$

<br>

**变换关系：** 设 $X' = LX$，$Y' = LY$，$L$ 为洛伦兹变换矩阵

**证明：**

$$
\begin{aligned}
X' \circ Y' &= (X')^T Y' \\
&= (LX)^T (LY) = X^T L^T L Y
\end{aligned}
$$

::right::

洛伦兹变换矩阵 $L$ 满足伪正交条件：

$$
L^T L = I
$$

因此：

$$
X^T L^T L Y = X^T I Y = X \circ Y
$$

<br>

<div class="my-5 py-3 px-5 border border-gray-200/50">

$$
X' \circ Y' = X \circ Y
$$

</div>

内积在洛伦兹变换下保持不变。

---
layout: two-cols
transition: slide-up
---

# 协变性条件的物理意义

::left::

**数学意义：**

- 四维矢量内积是**洛伦兹不变量**
- 在任何惯性参考系中数值相同
- 可逆变换确保物理结果的一致性

**物理意义：**

- 物理定律在所有惯性系中形式相同
- 通过不变量可大幅简化计算
- 无需担心参考系选择的影响

::right::

**实际应用：**

四维矢量模长是不变量：

$$
X \circ X = x^2 + y^2 + z^2 - c^2 t^2
$$

因此可以选择**最方便的参考系**进行计算 — 通常选质心系或静止系，结果自动满足协变性。

**例：** 两粒子碰撞问题，可在质心系中计算产生阈值，再变换回实验室系。

---
layout: two-cols
transition: slide-up
---

# 能量-动量关系

::left::

**四维速度的内积：**

$$
U \circ U = -c^2
$$

**四维动量的内积 — 静止系：**

$$
P \circ P = -\left(\frac{E_0}{c}\right)^2 = -m^2 c^2
$$

**四维动量的内积 — 任意系：**

$$
P \circ P = -\left(\frac{E_{tot}}{c}\right)^2 + p^2
$$

::right::

**相对论能量-动量关系：**

<div class="my-5 py-3 px-5 border border-gray-200/50">

$$
E_{tot}^2 = E_0^2 + p^2 c^2
$$

<p class="text-xs text-gray-400 text-center mt-2" v-mark.underline>相对论能量-动量关系</p>

</div>

<br>

**对光子：**

- $m = 0,\; v = c$
- $E_{tot} = pc$
- $P \circ P = 0$

光子不能静止，只能以光速运动。

---
layout: two-cols
transition: slide-up
---

<div class="absolute top-4 right-4 text-xs tracking-widest text-gray-400/70 uppercase border border-gray-200/30 px-2 py-0.5">
  物理应用
</div>

# 相对论多普勒效应

::left::

由四维波矢的洛伦兹变换：

$$
\begin{aligned}
k'_x &= \gamma\left(k_x - \frac{v}{c^2}\,\omega\right) \\
k'_y &= k_y \\
k'_z &= k_z \\
\omega' &= \gamma(\omega - v k_x)
\end{aligned}
$$

::right::

代入 $k_x = \dfrac{\omega}{c}\cos\theta$：

$$
\omega' = \gamma\,\omega\left(1 - \frac{v}{c}\cos\theta\right)
$$

**讨论：**

- $\theta = 0$：$\omega' = \gamma\omega(1 - v/c)$ — **蓝移**
- $\theta = \pi$：$\omega' = \gamma\omega(1 + v/c)$ — **红移**
- $\theta = \pi/2$：$\omega' = \gamma\omega$ — 纯相对论**时间膨胀**

---
layout: figure-side
figureCaption: 粒子碰撞湮灭产生光子
figureUrl: '/pair_annihilation_hd.gif'
figureSide: right
---

# 粒子碰撞湮灭产生光子

**四维动量（以光子形式出射）：**

- $P_1 = (\gamma m v,\;0,\;0,\;i\gamma m c)$
- $P_2 = (0,\;0,\;0,\;iMc)$
- $P_3 = (0,\;hf_1/c,\;0,\;ihf_1/c)$
- $P_4 = (\tfrac{hf_2}{c}\cos\theta,\;-\tfrac{hf_2}{c}\sin\theta,\;0,\;i\tfrac{hf_2}{c})$

**守恒 $P_1 + P_2 = P_3 + P_4$：**

$$
\begin{cases}
\gamma m v = \dfrac{hf_2}{c}\cos\theta \\[4pt]
0 = \dfrac{hf_1}{c} - \dfrac{hf_2}{c}\sin\theta \\[4pt]
\gamma m c^2 + Mc^2 = hf_1 + hf_2
\end{cases}
\quad\Rightarrow\quad
\cos\theta = \frac{v}{c}
$$

---
layout: figure-side
figureCaption: 光照射粒子产生新粒子对
figureUrl: '/pair_production_hd.gif'
figureSide: right
---

# 光照射粒子产生新粒子

**四维动量：**

- $P_1 = (\tfrac{hf}{c},\;0,\;0,\;i\tfrac{hf}{c})$ — 入射光子
- $P_2 = (0,\;0,\;0,\;iMc)$ — 静止靶粒子
- $P_3 = P_1 + P_2$ — 新粒子系统

**平方守恒 $|P_3|^2 = |P_1+P_2|^2$：**

$$
0 + 2hfM + (Mc)^2 \approx (M + 2m)^2 c^2
$$

<v-click>

**阈值条件：**

<div class="my-5 py-3 px-5 border border-gray-200/50" v-mark.circle>

$$
hf \approx 2mc^2\left(1 + \frac{m}{M}\right)
$$

</div>

入射光子能量必须至少是产生粒子静止能量的两倍。

</v-click>

---
layout: figure-side
figureCaption: 粒子的完全非弹性碰撞
figureUrl: '/relativistic_collision_hd.gif'
figureSide: right
---

# 完全非弹性碰撞

$P_1 + P_2 = P_3$，$P_3$ 为合并后粒子的四维动量。

<v-click>

**新粒子质量平方：**

$$
m_3^2 = m_1^2 + m_2^2 + 2\gamma_1\gamma_2 m_1 m_2 \frac{c^2 - v_1 v_2}{c^2}
$$

</v-click>

<v-click>

**新粒子速度：**

$$
v_3 = \frac{\gamma_1 m_1 v_1 + \gamma_2 m_2 v_2}{\gamma_1 m_1 + \gamma_2 m_2}
$$

与经典公式 $v = \dfrac{m_1 v_1 + m_2 v_2}{m_1 + m_2}$ 对比可见 $\gamma$ 因子的引入。

</v-click>

---
layout: figure-side
figureCaption: 粒子的完全弹性碰撞
figureUrl: '/elastic_collision_theta_alpha_hd.gif'
figureSide: right
---

# 完全弹性碰撞

**守恒 $P_1 + P_2 = P_3 + P_4$：**

- $P_1 = (\gamma_1 m v,\;0,\;0,\;i\gamma_1 m c)$ — 入射
- $P_2 = (0,\;0,\;0,\;iMc)$ — 静止靶
- $P_3 = \gamma_3 M (w\cos\theta,\;w\sin\theta,\;0,\;ic)$ — 反冲
- $P_4 = \gamma_4 m (r\cos\alpha,\;r\sin\alpha,\;0,\;ic)$ — 散射

利用内积关系可解出 $\theta,\alpha$ 与能量的精确关系：

$$
P_1 \circ P_2 = P_3 \circ P_4,\quad |P_3|^2 = -M^2 c^2,\quad |P_4|^2 = -m^2 c^2
$$

---
layout: figure-side
figureCaption: 康普顿散射
figureUrl: '/compton_scattering_hd.gif'
figureSide: right
---

# 康普顿散射

**守恒 $P_1 + P_2 = P_3 + P_4$：**

- $P_1 = (\tfrac{hf}{c},\;0,\;0,\;i\tfrac{hf}{c})$ — 入射光子
- $P_2 = (0,\;0,\;0,\;imc)$ — 静止电子
- $P_3 = \tfrac{hf'}{c}(\cos\theta,\;\sin\theta,\;0,\;i)$ — 散射光子
- $P_4 = \gamma m(\boldsymbol{v},\;ic)$ — 反冲电子

**巧妙技巧：** 用 $P_1 \circ P_2 = P_3 \circ P_4$ 避开反冲电子的具体参数。

$$
m c \cdot \frac{h}{\lambda} = \frac{h^2}{\lambda\lambda'}(1-\cos\theta) + m c \cdot \frac{h}{\lambda'}
$$

<v-click>

**结果：**

<div class="my-5 py-3 px-5 border border-gray-200/50" v-mark.circle>

$$
\lambda' - \lambda = \frac{h}{m_0 c}(1 - \cos\theta)
$$

</div>

其中 $\displaystyle \frac{h}{m_0 c} = \lambda_c \approx 2.426 \times 10^{-12}\,\text{m}$ 为**康普顿波长**。

</v-click>

**推导过程：** 从 $P_1 \circ P_2 = P_3 \circ P_4$ 出发，利用 $P_4 = P_1 + P_2 - P_3$ 代入展开（$P_3 \circ P_3 = 0$），整理即得。

---
layout: figure-side
figureCaption: 逆康普顿散射
figureUrl: '/inverse_compton_scattering_hd.gif'
figureSide: right
---

# 逆康普顿散射

高能电子与低能光子的相互作用：

- $P_1 = (\tfrac{hf}{c},\;0,\;0,\;i\tfrac{hf}{c})$ — 入射光子
- $P_2 = (\gamma_2 m v,\;0,\;0,\;i\gamma_2 m c)$ — 高速电子
- $P_3 = (\tfrac{hf'}{c},\;0,\;0,\;i\tfrac{hf'}{c})$ — 出射光子
- $P_4 = (\gamma_4 m v',\;0,\;0,\;i\gamma_4 m c)$ — 低能电子

<v-click>

对接近光速的电子 $(v \approx c)$：

$$
hf' \cdot \left(\frac{1}{\gamma_2 m c^2}\cdot hf + \frac{1}{2}\left(1-\frac{v}{c}\right)\right) \approx hf
$$

</v-click>

<v-click>

**天体物理应用：** 宇宙 X 射线和伽马射线的重要产生机制 — 高能宇宙线电子与 CMB 光子相互作用，将之散射到高能波段。

</v-click>

---
layout: default
---

# 实战举例：粒子衰变

> **问题：** 一个静质量为 $m$ 的粒子静止时衰变为两个光子。求每个光子的能量。

<v-click>

**四维动量守恒：** 衰变前 $P = (0, 0, 0, imc)$，衰变后 $P_1 + P_2 = P$

由光子性质 $|P_1|^2 = |P_2|^2 = 0$ 和动量守恒，可得两个光子能量相等：

<div class="my-4 py-3 px-5 border border-gray-200/50">

$$
E_1 = E_2 = \frac{mc^2}{2}
$$

</div>

</v-click>

<v-click>

**要点**：无需任何洛伦兹变换，仅用四维矢量不变量就得到了答案。这就是四维矢量方法的威力。

</v-click>

<div class="absolute top-4 right-4 text-xs tracking-widest text-gray-400/70 uppercase border border-gray-200/30 px-2 py-0.5">
  方法论总结
</div>

<br>

<div class="text-center text-xl font-light tracking-tight">

任给一个物理问题 → 构造对应的四维矢量 → 利用洛伦兹不变量 → 在最方便参考系求解

</div>

```mermaid {theme: 'neutral', scale: 0.85}
flowchart LR
    A["物理问题"] --> B["构造四维矢量"]
    B --> C["洛伦兹不变量"]
    C --> D["方便参考系求解"]
    D --> E(("答案"))
    style A fill:#f0f0f0,stroke:#999,stroke-width:1
    style E fill:#e8f0fe,stroke:#666,stroke-width:1
```

<span class="text-sm text-gray-500">核心优势：</span> 不必关心具体参考系中的繁琐变换，只需要抓住不变量，就能得到物理上正确的结论。

---
layout: two-cols
transition: slide-up
---

# 思考与总结

::left::

<div class="text-xs tracking-widest text-gray-400 uppercase mb-2">核心优势</div>

- 为理解相对论现象提供了统一且优雅的数学框架
- 将洛伦兹变换转化为简单的矢量运算
- 通过不变量自动满足协变性要求

<div class="text-xs tracking-widest text-gray-400 uppercase mt-6 mb-2">应用价值</div>

- 简化粒子物理计算
- 提供深刻的物理洞察
- 统一处理各类时空变换问题

::right::

<div class="text-xs tracking-widest text-gray-400 uppercase mb-2">学习建议</div>

- 竞赛中可用于验证经典方法的结果
- 重点理解构造不变量的思维方式
- 抽象的数学工具能推动对物理的深入思考

<div class="text-xs tracking-widest text-gray-400 uppercase mt-6 mb-2">典型步骤</div>

1. 识别问题中涉及的四维矢量
2. 写出守恒 / 变换关系
3. 利用内积不变量消去未知量
4. 解出目标物理量

---
layout: center
class: text-center
---

# 谢谢

<div class="text-gray-500 font-light tracking-wide">
  希望这篇基础的介绍性文章可以给你一些启示。
</div>

<div class="text-gray-400 font-light tracking-wide mt-6 text-sm">
  四维矢量的妙用远不只于此，它为我们理解相对论世界提供了一个强大而优雅的工具。
</div>

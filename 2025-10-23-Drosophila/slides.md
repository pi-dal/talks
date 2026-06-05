---
# try also 'default' to start simple
theme: seriph
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: /images/drosophila.jpg
# some information about your slides (markdown enabled)
title: 果蝇模型与生态理论
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
---

# 果蝇模型与生态理论

第三小组（cology：叶安睿，石若楠，孙钰阳，马铭轩，朱可怡，李冠烨）

汇报人：李冠烨

---
layout: two-cols
layoutClass: gap-16
hideInToc: true
---

# Contents

目录结构

::right::

<Toc text-sm minDepth="1" maxDepth="1" />

---

# 为何选择果蝇?

果蝇作为生态学模型的优势

- ⏱ 世代短、进化快：适合实验进化与重复试验
- 🧪 易饲养、成本低：食谱与温湿度等环境因子可精细控制
- 🧠 神经系统与遗传系统简单：小基因组、便于精确定位控制行为的基因、神经回路和激素通路
- 🧭 实验友好：在可控环境下可以通过精确操控生态因子，观察果蝇行为的变化，在微观世界中检验宏观的生态学理论
<br>

<span class="text-sm opacity-60">参考文献 <sup>[1]</sup><sup>[2]</sup></span>
<div class="text-xs opacity-60 mt-2 leading-relaxed">
  [1] Ashburner, M. <i>et al.</i> <i>Drosophila: A Laboratory Handbook</i>. 2nd edn (Cold Spring Harbor Laboratory Press, 2005).<br>
  [2] Kawecki, T. J. <i>et al.</i> Experimental evolution. <i>Trends Ecol. Evol.</i> <b>27</b>, 547–560 (2012).
</div>

<br>


---
level: 2
---
# ⏱ 世代短、进化快：适合实验进化与重复试验

<div class="grid grid-cols-1 md:grid-cols-[1.1fr_minmax(0,1fr)] gap-8 items-center mt-6">
  <div class="space-y-4 text-base leading-relaxed">
    <p class="opacity-90 text-[1.05rem]">黑腹果蝇的完整生活史压缩在短短数周内，便于在实验环境中快速迭代观测其群体动态。</p>
    <ol class="list-decimal pl-5 space-y-2 text-[1.05rem]">
      <li>羽化阶段</li>
      <li>食物聚集</li>
      <li>求偶场</li>
      <li>群体产卵</li>
      <li>幼虫孵化</li>
      <li>二三龄幼虫开始聚集协同掘洞、通气</li>
      <li>蛹期群聚：幼虫相邻处化蛹，延续群体结构</li>
    </ol>
  </div>
  <div class="flex justify-center">
    <div class="text-center text-xs sm:text-sm">
      <img src="/images/generation-short.png" alt="果蝇生活史阶段" class="w-full max-w-xl max-h-[52vh] object-contain rounded-md shadow" />
      <span class="text-[0.6rem] opacity-60 block mt-3">图源：Billeter, J. C., Bailly, T. P. M. & Kohlmeier, P. (2025)</span>
    </div>
  </div>
</div>


---
transition: slide-up
---

# 果蝇作为社会性昆虫简化模型的生态价值
这里主要研究了黑腹果蝇（_Drosophila melanogaster_）

- 群体动态（Group Dynamics）：果蝇的聚集不是被动巧合，而是由信息素主动调控的。
- 阿尔利效应（Allee Effect）：中间规模的群体最有利于个体适合度。
- 亲缘选择（Kin Selection）：即使在兼性社会性（Facultative Sociality）物种中，亲缘识别机制（Kin Recognition Mechanisms）和基于亲缘的利他行为（Altruism）或竞争规避仍然是其行为的一部分。
- 性学习与社会学习：揭示性选择理论与社会学习在果蝇这种模式生物的存在性。

<span class="text-sm opacity-60">参考文献 <sup>[3]</sup></span>
<div class="text-xs opacity-60 mt-2 leading-relaxed">Billeter, J. C., Bailly, T. P. M. & Kohlmeier, P. The social life of <i>Drosophila melanogaster</i>. <i>Insect. Soc.</i> <b>72</b>, 127–140 (2025).</div>

---
transition: slide-up
level: 2
title: 群体动态
---

# 果蝇作为社会性昆虫简化模型的生态价值

这里主要研究了黑腹果蝇（_Drosophila melanogaster_)

- <span class="text-xl md:text-2xl font-semibold">群体动态（Group Dynamics）</span>
<span class="text-lg md:text-xl font-semibold opacity-90">揭示群体行为的形成与调控机制</span>
  <div class="text-lg md:text-xl opacity-95 mt-3 leading-relaxed">果蝇的聚集不是被动巧合，而是由信息素主动调控的。先驱个体（Pioneer Flies）通过排泄物或残留信息素标记食物源，吸引后来者。同时，信息素浓度过高又会引发攻击和扩散。这展示了群体形成与解散的动态平衡，以及个体行为如何通过化学通信汇聚成群体模式。</div>

<span class="text-sm opacity-60">参考文献 <sup>[3]</sup></span>
<div class="text-xs opacity-60 mt-2 leading-relaxed">Billeter, J. C., Bailly, T. P. M. & Kohlmeier, P. The social life of <i>Drosophila melanogaster</i>. <i>Insect. Soc.</i> <b>72</b>, 127–140 (2025).</div>

---
transition: slide-up
level: 2
title: 阿尔利效应
---

# 果蝇作为社会性昆虫简化模型的生态价值

这里主要研究了黑腹果蝇（_Drosophila melanogaster_)

- <span class="text-sm opacity-20 transition-opacity duration-300 hover:opacity-60">群体动态（Group Dynamics）</span>
<span class="text-sm opacity-20 transition-opacity duration-300 hover:opacity-60">揭示群体行为的形成与调控机制</span>
- <span class="text-xl md:text-2xl font-semibold">阿尔利效应（Allee Effect）</span>
<span class="text-lg md:text-xl font-semibold opacity-90">展示群体规模对个体适合度的非线性影响</span>
  <div class="text-lg md:text-xl opacity-95 mt-3 leading-relaxed">正密度依赖（Positive Density Dependence）： 幼虫集群能更有效地挖掘隧道（Burrowing） 改善通气，并合作抑制霉菌生长，提高了生存率。雌性倾向于在已有适度数量个体的地点产卵，以获得好处。</div>
  <div class="text-lg md:text-xl opacity-95 mt-3 leading-relaxed">负密度依赖（Negative Density Dependence）：群体过密会导致资源竞争加剧，甚至引发同类相食。雌性会避免在信息素浓度过高的地点产卵。</div>
  <blockquote class="mt-4 border-l-3 border-primary pl-4 text-sm md:text-base italic opacity-85 leading-relaxed">
    <p class="mb-1 font-semibold not-italic text-primary-600">群体密度与阿尔利效应</p>
    <p>社会性昆虫的行为强烈依赖群体密度：当个体数太少时，无法维持巢的温度、食物供应或防御，这就是典型的阿尔利效应；而密度过高又带来资源竞争、疾病传播等负反馈。这种“密度依赖”正是生态系统动力学的基本原理之一。</p>
  </blockquote>

<span class="text-sm opacity-60">参考文献 <sup>[3]</sup></span>
<div class="text-xs opacity-60 mt-2 leading-relaxed">Billeter, J. C., Bailly, T. P. M. & Kohlmeier, P. The social life of <i>Drosophila melanogaster</i>. <i>Insect. Soc.</i> <b>72</b>, 127–140 (2025).</div>

---
transition: slide-up
level: 2
title: 亲缘选择
---

# 果蝇作为社会性昆虫简化模型的生态价值

这里主要研究了黑腹果蝇（_Drosophila melanogaster_)

- <span class="text-sm opacity-20 transition-opacity duration-300 hover:opacity-60">群体动态（Group Dynamics）</span>
<span class="text-sm opacity-20 transition-opacity duration-300 hover:opacity-60">揭示群体行为的形成与调控机制</span>
- <span class="text-sm opacity-20 transition-opacity duration-300 hover:opacity-60">阿尔利效应（Allee Effect）</span>
<span class="text-sm opacity-20 transition-opacity duration-300 hover:opacity-60">展示群体规模对个体适合度的非线性影响</span>
- <span class="text-xl md:text-2xl font-semibold">亲缘选择（Kin Selection）</span>
  <div class="text-lg md:text-xl opacity-95 mt-3 leading-relaxed">尽管果蝇群体常由非亲缘个体组成，但研究在幼虫阶段发现了亲缘选择的证据：</div>
  <div class="text-lg md:text-xl opacity-95 mt-3 leading-relaxed">1. 幼虫能识别并更倾向于与亲属（Kin）形成取食集群</div>
  <div class="text-lg md:text-xl opacity-95 mt-3 leading-relaxed">2. 在资源匮乏时，幼虫会优先取食非亲缘个体的卵，从而避免损害自身基因的间接适合度</div>
  <div class="text-lg md:text-xl opacity-95 mt-3 leading-relaxed">即使在兼性社会性（Facultative Sociality）物种中，亲缘识别机制（Kin Recognition Mechanisms）和基于亲缘的利他行为（Altruism）或竞争规避仍然是其行为的一部分。</div>

<span class="text-sm opacity-60">参考文献 <sup>[3]</sup></span>
<div class="text-xs opacity-60 mt-2 leading-relaxed">Billeter, J. C., Bailly, T. P. M. & Kohlmeier, P. The social life of <i>Drosophila melanogaster</i>. <i>Insect. Soc.</i> <b>72</b>, 127–140 (2025).</div>

---
transition: slide-up
level: 2
title: 性学习与社会学习
---

# 果蝇作为社会性昆虫简化模型的生态价值

这里主要研究了黑腹果蝇（_Drosophila melanogaster_)

- <span class="text-sm opacity-20 transition-opacity duration-300 hover:opacity-60">群体动态（Group Dynamics）</span>
<span class="text-sm opacity-20 transition-opacity duration-300 hover:opacity-60">揭示群体行为的形成与调控机制</span>
- <span class="text-sm opacity-20 transition-opacity duration-300 hover:opacity-60">阿尔利效应（Allee Effect）</span>
<span class="text-sm opacity-20 transition-opacity duration-300 hover:opacity-60">展示群体规模对个体适合度的非线性影响</span>
- <span class="text-sm opacity-20 transition-opacity duration-300 hover:opacity-60">亲缘选择（Kin Selection）</span>
- <span class="text-xl md:text-2xl font-semibold">性学习与社会学习</span>
  <div class="text-lg md:text-xl opacity-95 mt-3 leading-relaxed">雄性根据对手密度调整精液投资（Adjustment of Ejaculate Investment）的策略，是性选择理论的经典体现。</div>
  <div class="text-lg md:text-xl opacity-95 mt-3 leading-relaxed">雌性通过化学线索进行配偶选择复制（Mate Choice Copying），则证明了社会学习在非人类物种中也能塑造“文化传统（Cultural Traditions）”。</div>

<span class="text-sm opacity-60">参考文献 <sup>[3]</sup></span>
<div class="text-xs opacity-60 mt-2 leading-relaxed">Billeter, J. C., Bailly, T. P. M. & Kohlmeier, P. The social life of <i>Drosophila melanogaster</i>. <i>Insect. Soc.</i> <b>72</b>, 127–140 (2025).</div>

---
transition: fade-out
level: 2
---

# 环境对果蝇的影响与生态理论的解释

<div class="grid grid-cols-2 gap-8 items-start">
  <div>
    <h2 class="text-xl font-600 mb-2">热胁迫下果蝇性状的变化</h2>
    <p class="opacity-75 mb-2">从图表可以不难看出：</p>
    <ol class="list-decimal pl-5 leading-relaxed">
      <li>热胁迫使得果蝇生存能力下降：39°C、6 小时的热胁迫处理后，果蝇幼虫到成虫的存活率从25°C常温环境下的65.7±6.8%显著降至34.0±7.6%，且热胁迫会增加种群内个体的生存差异</li>
      <li>热胁迫使得发育时间延长，且不同品系组间遗传变异差异显著</li>
    </ol>
  </div>
  <div class="w-full h-[70vh] flex items-start justify-center pt-4">
    <div class="text-center text-xs sm:text-sm">
      <img src="/images/drosophila-heat-stress-effects.png" alt="热胁迫对果蝇影响" class="max-h-[70vh] w-full object-contain rounded-md shadow-lg" />
      <span class="text-[0.6rem] opacity-60 block mt-3">图源：Billeter, J. C., Bailly, T. P. M. & Kohlmeier, P. (2025)</span>
    </div>
  </div>
</div>

---
level: 2
title: 生态理论对热胁迫改变性状的解释
---

# 环境对果蝇的影响与生态理论的解释

生态理论对热胁迫改变性状的解释

- 自然选择理论：热胁迫作为定向选择压力，筛选出对高温适应的基因型。
- 表型可塑性理论：可诱导耐热性，但伴随发育延迟与权衡成本。
- 遗传变异与环境异质性理论：热胁迫揭示隐性变异并重塑性状相关性。
- 生活史权衡理论：环境压力会重排生命史性状的资源分配优先级。

<div class="text-xs opacity-60 mt-2 leading-relaxed">Billeter, J. C., Bailly, T. P. M. & Kohlmeier, P. The social life of <i>Drosophila melanogaster</i>. <i>Insect. Soc.</i> <b>72</b>, 127–140 (2025).</div>

---
transition: slide-up
level: 2
title: 自然选择理论
---

# 环境对果蝇的影响与生态理论的解释

生态理论对热胁迫改变性状的解释

- <span class="text-xl md:text-2xl font-semibold">自然选择理论</span>
  <div class="text-base opacity-90 mt-2 leading-relaxed">热胁迫作为定向选择压力，筛选出对高温适应的基因型。常温下发育快的品系因代谢速率可能更高，能更快应对温度升高，因此在热胁迫后拥有更高存活率。</div>


<span class="text-sm opacity-60">参考文献 <sup>[4]</sup></span>
<div class="text-xs opacity-60 mt-2 leading-relaxed">Billeter, J. C., Bailly, T. P. M. & Kohlmeier, P. The social life of <i>Drosophila melanogaster</i>. <i>Insect. Soc.</i> <b>72</b>, 127–140 (2025).</div>

---
transition: slide-up
level: 2
title: 表型可塑性理论
---

# 环境对果蝇的影响与生态理论的解释

生态理论对热胁迫改变性状的解释

- <span class="text-sm opacity-20 transition-opacity duration-300 hover:opacity-60">自然选择理论</span>
- <span class="text-xl md:text-2xl font-semibold">表型可塑性理论</span>
  <div class="text-base opacity-90 mt-2 leading-relaxed">果蝇耐热性是典型的可塑性性状。非致死高温能诱导耐热能力，但热胁迫通过诱导热休克蛋白（如 Hsp70）提升短期耐热性时，也会延长发育时间并改变性状间关联（如削弱繁殖力与发育时间的负相关），体现了表型可塑性的收益-成本权衡。</div>

<span class="text-sm opacity-60">参考文献 <sup>[4]</sup></span>
<div class="text-xs opacity-60 mt-2 leading-relaxed">Billeter, J. C., Bailly, T. P. M. & Kohlmeier, P. The social life of <i>Drosophila melanogaster</i>. <i>Insect. Soc.</i> <b>72</b>, 127–140 (2025).</div>

---
transition: slide-up
level: 2
title: 遗传变异与环境异质性理论
---

# 环境对果蝇的影响与生态理论的解释

生态理论对热胁迫改变性状的解释

- <span class="text-sm opacity-20 transition-opacity duration-300 hover:opacity-60">自然选择理论</span>
- <span class="text-sm opacity-20 transition-opacity duration-300 hover:opacity-60">表型可塑性理论</span>
- <span class="text-xl md:text-2xl font-semibold">遗传变异与环境异质性理论</span>
  <div class="text-base opacity-90 mt-2 leading-relaxed">环境异质性（热胁迫 vs. 常温）改变了遗传变异的表达。热胁迫显著增加组内环境变异，打破机体稳态，使被发育缓冲机制（如 Hsp90 介导的表型稳健性）掩盖的隐性变异暴露，重塑性状相关性并提升种群的进化潜力。</div>

<span class="text-sm opacity-60">参考文献 <sup>[4]</sup></span>
<div class="text-xs opacity-60 mt-2 leading-relaxed">Billeter, J. C., Bailly, T. P. M. & Kohlmeier, P. The social life of <i>Drosophila melanogaster</i>. <i>Insect. Soc.</i> <b>72</b>, 127–140 (2025).</div>

---
transition: slide-up
level: 2
title: 生活史权衡理论
---

# 环境对果蝇的影响与生态理论的解释

生态理论对热胁迫改变性状的解释

- <span class="text-sm opacity-20 transition-opacity duration-300 hover:opacity-60">自然选择理论</span>
- <span class="text-sm opacity-20 transition-opacity duration-300 hover:opacity-60">表型可塑性理论</span>
- <span class="text-sm opacity-20 transition-opacity duration-300 hover:opacity-60">遗传变异与环境异质性理论</span>
- <span class="text-xl md:text-2xl font-semibold">生活史权衡理论</span>
  <div class="text-base opacity-90 mt-2 leading-relaxed">果蝇在不同环境下表现出不同的生活史权衡。常温下，发育速度与繁殖力的负相关体现了“生长-繁殖”的资源分配权衡；热胁迫后，这一权衡被削弱，转而出现“发育速度–耐热生存”的关联，说明环境压力会重排生活史性状的资源分配优先级。</div>

<span class="text-sm opacity-60">参考文献 <sup>[4]</sup></span>
<div class="text-xs opacity-60 mt-2 leading-relaxed">Billeter, J. C., Bailly, T. P. M. & Kohlmeier, P. The social life of <i>Drosophila melanogaster</i>. <i>Insect. Soc.</i> <b>72</b>, 127–140 (2025).</div>

---
transition: fade-out
---

# 果蝇的共存机制

本实验主要比较黑腹果蝇（_Drosophila melanogaster_）与伊米果蝇（_D. immigrans_）。

### 为何研究二者？

- 全球共域：二者都是全球广布的果蝇种群，在同一季节、同一果园环境中活动。
- 资源重叠：都以腐烂水果为主要资源，产卵、取食与幼虫发育的生态位高度重叠。
- 生活史可比：同为全变态昆虫（卵–幼虫–蛹–成虫），便于对照分析各阶段的互作。

<div class="grid grid-cols-2 gap-6 mt-6">
  <figure class="flex flex-col items-center text-center text-sm">
    <img src="/images/Drosophila_melanogaster.jpg" alt="黑腹果蝇" class="w-full max-w-xs h-52 rounded-md shadow-md object-contain bg-white" />
    <figcaption class="mt-2">
      <div class="text-sm opacity-90">黑腹果蝇 (_D. melanogaster_)</div>
      <span class="text-[0.6rem] opacity-60 block mt-2">图源：Wikipedia</span>
    </figcaption>
  </figure>
  <figure class="flex flex-col items-center text-center text-sm">
    <img src="/images/Drosophila_immigrans.jpg" alt="伊米果蝇" class="w-full max-w-xs h-52 rounded-md shadow-md object-contain bg-white" />
    <figcaption class="mt-2">
      <div class="text-sm opacity-90">伊米果蝇 (_D. immigrans_)</div>
      <span class="text-[0.6rem] opacity-60 block mt-2">图源：Wikipedia</span>
    </figcaption>
  </figure>
</div>



<span class="text-sm opacity-60">参考文献 <sup>[4]</sup></span>
<div class="text-xs opacity-60 mt-2 leading-relaxed">Billeter, J. C., Bailly, T. P. M. & Kohlmeier, P. The social life of <i>Drosophila melanogaster</i>. <i>Insect. Soc.</i> <b>72</b>, 127–140 (2025).</div>

---
transition: slide-up
level: 2
title: 共存的可能因素
---

# 果蝇的共存机制

比较对象：黑腹果蝇（_D. melanogaster_） vs. 伊米果蝇（_D. immigrans_）

### 共存的可能因素

- 体型大小，完成生长发育所需要的营养多少

- 发育速度的快慢

- 产卵器的长短

- 对温度环境的敏感性

- ...


---
transition: slide-up
level: 2
title: 现代共存理论框架
---

# 果蝇的共存机制

比较对象：黑腹果蝇（_D. melanogaster_） vs. 伊米果蝇（_D. immigrans_）

<div class="grid grid-cols-1 md:grid-cols-[1.05fr_minmax(0,1fr)] gap-8 items-start mt-6">
  <div class="max-w-100 mx-auto text-xs leading-snug">
    <h3 class="text-base font-semibold mb-3">现代共存理论框架</h3>
    <table class="w-full border-collapse text-left">
      <thead class="bg-gray-100">
        <tr>
          <th class="px-2 py-1 font-semibold">区域</th>
          <th class="px-2 py-1 font-semibold">代表意义</th>
          <th class="px-2 py-1 font-semibold">生态机制</th>
          <th class="px-2 py-1 font-semibold">结果</th>
        </tr>
      </thead>
      <tbody>
        <tr class="border-t">
          <td class="px-2 py-1 font-semibold">右侧斜线区（虚线右）</td>
          <td class="px-2 py-1 font-semibold">稳定共存区</td>
          <td class="px-2 py-1">生态位差异 &gt; 适合度差异</td>
          <td class="px-2 py-1">可长期共存（≈13%）</td>
        </tr>
        <tr class="border-t bg-gray-50">
          <td class="px-2 py-1 font-semibold">左侧虚线区（灰云主要落点）</td>
          <td class="px-2 py-1 font-semibold">优先效应区</td>
          <td class="px-2 py-1">生态位差异不足，竞争强</td>
          <td class="px-2 py-1">“谁先占资源谁赢”，主导现实格局（≈85%）</td>
        </tr>
        <tr class="border-t">
          <td class="px-2 py-1 font-semibold">上方白区</td>
          <td class="px-2 py-1 font-semibold">伊米果蝇优势区</td>
          <td class="px-2 py-1">成虫阶段适合度更高（FR &gt; 1）</td>
          <td class="px-2 py-1">伊米果蝇排斥黑腹果蝇</td>
        </tr>
        <tr class="border-t bg-gray-50">
          <td class="px-2 py-1 font-semibold">下方白区</td>
          <td class="px-2 py-1 font-semibold">黑腹果蝇优势区</td>
          <td class="px-2 py-1">幼虫阶段适合度更高（FR &lt; 1）</td>
          <td class="px-2 py-1">黑腹果蝇排斥伊米果蝇</td>
        </tr>
      </tbody>
    </table>
  </div>
  <div class="flex justify-center">
    <div class="text-center text-xs sm:text-sm">
      <img
        src="/images/drosophila-priority-effect.png"
        alt="现代共存理论框架解读"
        class="w-full max-w-2xl max-h-[28vh] object-contain mx-auto rounded-md shadow"
      />
      <span class="text-[0.6rem] opacity-60 block mt-3">参考文献 <sup>[5]</sup></span>
      <div class="text-[0.55rem] opacity-50 mt-1.5 leading-relaxed">
        Gong, X., Chen, F., Gao, H. & Xi, X. (2023). Competition between two Drosophila species during larval and adult stages and its effect on their coexistence. Biodiversity Science 31, 22603.
      </div>
    </div>
  </div>
</div>


---
transition: slide-up
level: 2
title: 不同阶段的优先效应
---

# 果蝇的共存机制

比较对象：黑腹果蝇（_D. melanogaster_） vs. 伊米果蝇（_D. immigrans_）

<div class="flex justify-center mt-4">
  <div class="text-center text-xs sm:text-sm">
    <img
      src="/images/drosophila-life-stage-coexistence.png"
      alt="幼虫与成虫阶段的现代共存理论框架"
      class="w-full max-w-2xl max-h-[28vh] object-contain mx-auto"
    />
    <span class="text-[0.6rem] opacity-60 block mt-3">参考文献 <sup>[5]</sup></span>
    <div class="text-[0.55rem] opacity-50 mt-1.5 leading-relaxed">Gong, X., Chen, F., Gao, H. & Xi, X. (2023). Competition between two Drosophila species during larval and adult stages and its effect on their coexistence. Biodiversity Science 31, 22603.</div>
  </div>
</div>

<div class="grid grid-cols-1 md:grid-cols-2 gap-6 mt-6 text-sm leading-relaxed">
  <div>
    <h3 class="text-base font-semibold mb-1">阶段性优势互补</h3>
    <p class="opacity-90">
      幼虫期：黑腹果蝇适合度更高 → 资源利用效率强、耐高湿；<br>
      成虫期：伊米果蝇适合度更高 → 产卵器长、空间利用率高。
    </p>
  </div>
  <div>
    <h3 class="text-base font-semibold mb-1">优先效应主导共存</h3>
    <p class="opacity-90">
      多数点落在“Priority effects region”表示两种果蝇生态位高度重叠；<br>
      竞争结果取决于谁先占资源谁赢，在自然界的多点离散环境中形成动态共存格局。
    </p>
  </div>
</div>

---
transition: slide-left
---

# 果蝇模型的局限性

- 实验环境过于可控，缺乏自然复杂性与不可预测干扰
- 缺乏群落层次与空间异质性，难以模拟真实生态网络
- 时间尺度短，难以捕捉长期生态反馈与演替过程
- 生态适应性被低估，实验条件难以完全呈现快速进化与基因流动

<div class="flex justify-center mt-6">
  <div class="text-center text-xs sm:text-sm">
    <img
      src="/images/no_fruit_fly_lab.png"
      alt="果蝇模型的局限性"
      class="w-full max-w-3xl max-h-[30vh] object-contain mx-auto"
    />
    <span class="text-[0.6rem] opacity-60 block mt-3">图源：NASA</span>
  </div>
</div>

---
transition: slide-up
---

# 从实验室到自然生态：宏观外推

- 适应性追踪（Adaptive Tracking）：果蝇可在数月内快速演化，实现生态与进化同步
- 波动选择（Fluctuating Selection）：环境变化反复重塑选择方向，协助维持遗传多样性
- 生态反馈（Eco-evolutionary Feedback）：多基因快速响应令种群分布边界更灵活、更具可塑性

> 小尺度实验揭示宏观规律：季节波动 → 多样性维持 → 群落稳定性

<div class="flex justify-center mt-6">
  <div class="text-center text-xs sm:text-sm">
    <img
      src="/images/drosophila-eco-feedback-framework.jpg"
      alt="果蝇生态反馈与共存框架示意"
      class="w-full max-w-3xl max-h-[30vh] object-contain mx-auto"
    />
    <span class="text-[0.6rem] opacity-60 block mt-3">参考文献 <sup>[6]</sup></span>
    <div class="text-[0.55rem] opacity-50 mt-1.5 leading-relaxed">
      Rudman S. M. et al. (2022) Direct observation of adaptive tracking on ecological time scales in <i>Drosophila</i>. <i>Science</i> <b>375</b>: eabj7484.
    </div>
  </div>
</div>

---
transition: fade
---

# 生态系统层级的反馈与共存

- 果蝇性状变化（发育速率、代谢率）影响寄生蜂、真菌等多营养级互作
- 果蝇–寄生蜂系统呈现“时间错位 + 密度反馈”的稳定动态模式
- 跨营养级的动态平衡体现生态系统的多层共存机制与生态韧性

> 小模型 → 多层生态反馈 → 理解生态韧性与多样性维持


<span class="text-[0.6rem] opacity-60 block mt-3">参考文献 <sup>[6]</sup></span>
    <div class="text-[0.55rem] opacity-50 mt-1.5 leading-relaxed">Rudman S. M. et al. (2022) Direct observation of adaptive tracking on ecological time scales in Drosophila Science 375: eabj7484.</div>


---
layout: center
class: text-left
---

# 参考文献

1. Ashburner, M., Golic, K. G. & Hawley, R. S. <i>Drosophila: A Laboratory Handbook</i>. 2nd edn (Cold Spring Harbor Laboratory Press, 2005).
2. Kawecki, T. J. <i>et al.</i> Experimental evolution. <i>Trends Ecol. Evol.</i> <b>27</b>, 547–560 (2012).
3. Billeter, J. C., Bailly, T. P. M. & Kohlmeier, P. The social life of Drosophila melanogaster. <i>Insect. Soc.</i> <b>72</b>, 127–140 (2025). https://doi.org/10.1007/s00040-024-00990-3.
4. Krebs, R. A. & Loeschcke, V. A genetic analysis of the relationship between life-history variation and heat-shock tolerance in Drosophila buzzatii. <i>Nature</i> <b>390</b>, 398–401 (1997).
5. Gong, X., Chen, F., Gao, H. & Xi, X. (2023). Competition between two Drosophila species during larval and adult stages and its effect on their coexistence. Biodiversity Science 31, 22603.
6. Rudman S. M. et al. (2022) Direct observation of adaptive tracking on ecological time scales in Drosophila Science 375: eabj7484.

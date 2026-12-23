---
theme: seriph
title: 不染色识别活细胞有丝分裂周期
date: 2026-12-23
slug: Label-Free-Cell-Cycle
info: Label-free live-cell mitotic cycle classification on BBBC048 via cross-modal distillation & virtual DNA staining (Introduction to AI)
colorSchema: light
aspectRatio: 16/9
canvasWidth: 980
transition: slide-left
lineNumbers: false
layout: default
---

<div class="grid grid-cols-[1.24fr_0.96fr] gap-8 items-center h-full text-left">
  <div class="flex flex-col gap-5 items-start text-left">
    <h1 class="!text-[2.4rem] !leading-[1.2] !my-0">不染色识别活细胞<br />有丝分裂周期</h1>
    <p class="!text-[15px] !text-[#4B5B52] !my-0 leading-relaxed max-w-[490px]">从实验五的 3 层 CNN 与交叉熵出发，针对 3.2 万张活细胞显微照里“样本极度不均”和“荧光染色伤细胞”两个难题，用环形打分、跨模态师生蒸馏与虚拟荧光染色，让模型上线后<b>只靠自然光就能认准 7 个分裂阶段</b>，并做成可实时拖图测试的网页工作台。</p>
    <div class="pt-4 mt-1 w-full border-t border-[#DDE5E0] flex flex-col gap-1.5 text-xs font-mono text-[#5D6E65]">
      <div class="flex flex-wrap gap-x-5 gap-y-1">
        <span class="font-semibold text-[#18201B]">李冠烨 · 许辰楠 · 邢艺瀚</span>
        <span>PyTorch / FastAPI / Vue 3</span>
        <span>BBBC048</span>
      </div>
      <a href="https://github.com/pi-dal/Introduction-to-Artificial-Intelligence-pre" target="_blank" class="text-[11px] text-[#256B4B] hover:underline !border-none">
        github.com/pi-dal/Introduction-to-Artificial-Intelligence-pre
      </a>
    </div>
  </div>
  <div class="flex items-center justify-center">
    <MitoticCycleDiagram />
  </div>
</div>

<!--
⏱️ 0:00–0:25（25 秒）
大家好，我们小组是李冠烨、许辰楠、邢艺瀚。
实验五里大家刚写过识别猫狗汽车的 3 层 CNN 和 AlexNet。今天分享我们怎么从这个起点出发，真正解决一个生物显微难题：训练时借用染色照片教学，上线后彻底去掉有毒荧光染色，让模型只看明场和暗场自然光就能认出活细胞处在分裂的哪一阶段，并做成网页工具。
-->

---

## 从 CIFAR-10 到活细胞照片：数据特点与预处理改进

<div class="grid grid-cols-[1.42fr_1fr] gap-6 items-center mt-2">
  <div class="ed-img">
    <img src="/images/fig1_dataset_eda.png" alt="3.2 万张活细胞分布与七个阶段真实显微照" class="w-full max-h-[368px] object-contain mx-auto" />
  </div>
  <div class="flex flex-col divide-y divide-[#E2E8E4] text-xs">
    <div class="pb-3.5">
      <div class="font-semibold text-[13px] text-[#18201B] mb-1">两大难题：荧光有毒 + 955:1 极度不均</div>
      <p class="!my-0 leading-relaxed">每个细胞拍 3 张 <code>66×66</code> 小图：明场看轮廓、暗场看内部颗粒、核荧光照亮 DNA。但荧光染料有毒，拍完细胞即失活；且 97.8% 都在平时长身体，最稀有的「分裂后期」全库仅 <b>15 张</b>。</p>
    </div>
    <div v-click="1" class="py-3.5">
      <div class="font-semibold text-[13px] text-[#256B4B] mb-1">数据加速：分段下载省掉 88% 流量</div>
      <p class="!my-0 leading-relaxed">官方压缩包有 1.5 GB。我们不整包下载，而是读取远端目录后<b>按字节分段只拉取 180.8 MB</b> 核心细胞图，整理成缓存文件，3.2 万张图读进内存只要 <b>0.4 秒</b>。</p>
    </div>
    <div v-click="2" class="pt-3.5">
      <div class="font-semibold text-[13px] text-[#256B4B] mb-1">防泄题切分 + 360° 旋转增强与加权抽样</div>
      <p class="!my-0 leading-relaxed">按 70/15/15 严格分出训练与测试集（15 张后期固定分 10/3/2）；把实验五的左右翻转扩成 <b>360° 任意旋转</b>（贴合细胞在液体里翻滚），并按 <code>1/√数量</code> 适度提高稀有类抽样频率。</p>
    </div>
  </div>
</div>

<!--
⏱️ 0:25–1:05（40 秒 · 2 次点击）
[进页] 先看数据和实验五 CIFAR-10 的差别：这里每个细胞拍了明场、暗场和有毒的核荧光三张小图。我们要解决的核心问题就是上线时不染色、只靠前两张自然光把细胞认准。同时 97.8% 都在平时长身体，分裂后期全库只有 15 张。
[点击 1] 工程上先省时间：官方包 1.5GB，我们解析目录后只分段拉取 180.8MB 核心图打成缓存，0.4 秒秒开。
[点击 2] 预处理严格防泄题切分，把左右翻转扩成 360 度旋转，再温和提高稀有分裂期的抽样频率。
-->

---
layout: two-cols-header
---

## 损失函数改进：把 7 期循环顺序写进打分规则

::left::

```python {all|1-2|4-6|8-9|all}
# 1. 算 7 个阶段在圆环上相差几格（0 到 3 格）
diff = (idx[:, None] - idx[None, :]).abs()
dist = torch.minimum(diff, 7 - diff)

# 2. 相邻阶段柔和过渡 + 按样本数量反比给稀有类加权
soft_y = F.softmax(-dist / 0.35, dim=-1)
ce = -(soft_y[y] * F.log_softmax(logits, dim=-1)).sum(-1)

# 3. 预测越偏离真实阶段，按步数平方加重扣分（仍连续可导）
pen = (F.softmax(logits, dim=-1) * dist.pow(2)[y]).sum(-1)
loss = (ce * class_weights[y]).mean() + 0.25 * pen.mean()
```

<div class="border-l-2 border-[#256B4B] pl-3 mt-3.5 text-xs flex flex-col gap-1.5 text-[#37463E]">
  <div><b>为什么改得通：</b>整段运算仍然连续可导，反向传播能把梯度直接引向稀有分裂期和正确顺序。</div>
  <div><b>配套优化：</b>把固定学习率 <code>Adam</code> 换成带权重衰减的 <code>AdamW</code>，学习率随轮数平滑下降（余弦退火）防震荡。</div>
</div>

::right::

<div class="pl-5 h-full flex flex-col justify-between gap-3">
  <div class="flex-1">
    <ClockLossDiagram />
  </div>
  <p class="!text-[11.5px] !text-[#44544C] !my-0 border-t border-[#E2E8E4] pt-2.5 leading-relaxed">
    <b>实验五的普通交叉熵哪里不行：</b>它把 7 期当成猫、狗、飞机一样互不相关。在 955:1 分布下，模型闭眼全猜普通细胞就能拿 77.8% 总准确率，分裂期却漏掉超过七成。
  </p>
</div>

<!--
⏱️ 1:05–1:50（45 秒 · 代码高亮）
[进页] 实验五用的标准交叉熵把 7 个阶段当成猫和狗，在 955:1 下模型闭眼猜普通细胞就能拿 77.8%，分裂期却漏掉七成。
[点击 1 → 1–2 行] 但细胞分裂像走时钟，末期结束后回到 G1。我们先算出任意两个阶段在圆环上相差几格。
[点击 2 → 4–6 行] 一边用柔和标签刻画相邻过渡，一边按样本量反比给 15 张稀有照加权（上限 12 倍防过拟合）。
[点击 3 → 8–9 行] 最后按偏离格数的平方加重扣分：猜错隔壁轻罚，跨半圈乱猜重罚，整段依然连续可导。
-->

---

## 网络结构演进：从 3 层 CNN 到零染色蒸馏版 M6

<div class="mt-2">
  <ArchitectureDiagram />
</div>

<!--
⏱️ 1:50–2:35（45 秒 · 2 次点击）
[进页 → M1] 看网络结构怎么一步步升级。M1 复刻实验五 3 层 CNN，无归一化、全连接层占 96% 参数，极易死记大类。
[点击 1 → M2/M3、M4] M2 加残差跳线和全局平均池化，参数少了 11%、深度翻倍；M3 加轻量化注意力每秒扫近 3,000 个细胞；M4 改造 ResNet-18 首层，把 7×7 改成 3×3 并去掉首次压缩，直接在 66×66 小图上保住 4 倍染色体清晰度。
[点击 2 → M6] 但 M4 仍然依赖有毒荧光染色。所以我们设计了核心模型 M6：只在训练时请 M4 当老师带教，上线后彻底去掉荧光通道，只看明场和暗场自然光。
-->

---

## 怎么做到不染色：之前的问题与跨模态带教方案

<div class="grid grid-cols-2 gap-4 mb-3 px-3.5 py-2.5 bg-[#FBF6EE] border-l-2 border-[#B86B1B] rounded-r text-[11.5px]">
  <div>
    <div class="font-semibold text-[#8A4B12] mb-0.5">问题一：染色版 M4 很准，但没解决“活细胞存活”</div>
    <p class="!my-0 !text-[#4B443B] leading-snug">M4 用全 3 通道虽拿到 86.5% 均衡分，但核荧光染料有毒，拍完细胞立刻失活，无法继续培养或追踪。</p>
  </div>
  <div>
    <div class="font-semibold text-[#8A4B12] mb-0.5">问题二：直接删掉荧光训 M5，中期召回暴跌到 20%</div>
    <p class="!my-0 !text-[#4B443B] leading-snug">细胞核排布藏在细胞内部、明暗场对比极弱；直接去掉荧光从零硬训，外观仍是圆球的中期大量误判成 S / G2，宏平均 F1 仅 68.8%。</p>
  </div>
</div>

<div v-click="1">
  <LabelFreeMethodDiagram />
</div>

<!--
⏱️ 2:10–3:05（55 秒 · 1 次点击 · 专门把“之前的问题”和“怎么做到不染色”一次讲透）
[进页] 讲核心模型前，先直面我们前面遇到的两个卡点：第一，带荧光的 M4 虽然准，但染料有毒、拍完细胞就死了，其实没解决活细胞不染色的核心问题；第二，如果简单把荧光通道删掉直接训旧版 M5，因为 DNA 排布在自然光里对比极弱，圆球状的中期召回直接掉到 20%，错误到处乱飘。
[点击 1] 怎么破局？思路像教练带学员练盲打：利用历史库里“明暗场和核荧光一一配对”的照片，在训练期让冻结的染色教师 M4 当参照，通过三条线带教只看明场和暗场的学生 M6——一靠跨模态蒸馏把老师的特征和判断思路传过来；二挂一个虚拟荧光解码器，逼 M6 只看自然光就逐像素画出细胞核荧光，专门给分裂期加权，硬练出看穿细胞核的眼力；三配环形打分保住 7 期顺序。等训练完成上线后，直接撤掉老师、彻底不用染料，只拍明场和暗场并转 4 个 90 度平均推理，活细胞 100% 保持存活。
-->

---

## 虚拟荧光染色实测：只看自然光也能还原细胞核 DNA

<div class="ed-img mt-1">
  <img src="/images/fig8_virtual_staining.png" alt="M6 纯自然光虚拟荧光染色 4x7 实测对比图" class="w-full max-h-[304px] object-contain mx-auto" />
</div>

<div class="grid grid-cols-3 divide-x divide-[#DFE7E2] mt-3.5 text-xs">
  <div class="pr-4">
    <div class="font-semibold text-[#18201B] mb-0.5">只给前两行，画出了第三行</div>
    <p class="!my-0 !text-[#4B5B52] leading-snug">推理时模型只能看到最上面两行无染色自然光图；第三行是 M6 凭明暗场微弱纹理实时画出的核 DNA 虚拟荧光，最底行是真实染色对照。</p>
  </div>
  <div v-click="1" class="px-4">
    <div class="font-semibold text-[#256B4B] mb-0.5">连中期赤道板与双子核都还原出来</div>
    <p class="!my-0 !text-[#4B5B52] leading-snug">不仅间期圆核贴合精准，第 5 列中期的细长赤道板、第 6 列正在拉开的姐妹核、第 7 列分离的双子核均与真实染色高度一致。</p>
  </div>
  <div v-click="2" class="pl-4">
    <div class="font-semibold text-[#1F5A3F] mb-0.5">4,840 个陌生细胞定量验证</div>
    <p class="!my-0 !text-[#4B5B52] leading-snug">整套测试集平均重建信噪比 <b>PSNR = 33.35 dB</b>、逐像素相关性 <b>r = 0.9911</b>，证明纯自然光特征已真正编码了细胞核信息。</p>
  </div>
</div>

<!--
⏱️ 3:05–3:35（30 秒 · 2 次点击）
[进页] 刚才的带教方法到底有没有真让网络看懂细胞核？直接看陌生测试集上的实测对比图：模型只能看到上面两行明场和暗场，第三行是它自己画出的虚拟核荧光，最底行是用来对照的真实 PI 染色。
[点击 1] 可以看到不只是圆圆的生长期，连第 5 列最难的中期赤道板、第 6 列拉开的双叶、第 7 列两个独立子核都准确画了出来。
[点击 2] 4,840 个陌生细胞平均 PSNR 33.35 dB、像素相关性高达 0.9911，说明自然光分支真的把细胞核信息学进去了。
-->

---

## 七组控制变量实验对比（4,840 个陌生测试细胞）

<div class="mt-1.5">
  <BenchmarkTable />
</div>

<div class="grid grid-cols-3 divide-x divide-[#DFE7E2] mt-4 pt-1 text-xs">
  <div v-click="1" class="pr-4">
    <div class="font-mono text-base font-semibold text-[#256B4B] tabular-nums">81.4% · 0.19 格</div>
    <p class="!my-0.5 !text-[#4B5B52] leading-snug">零染色 M6 在<b>总准确率（81.4% vs 80.0%）</b>、<b>综合排序（97.4% vs 97.2%）</b>和<b>平均偏差（0.19 vs 0.20 格）</b>三项上反超染色教师 M4。</p>
  </div>

  <div v-click="2" class="px-4">
    <div class="font-mono text-base font-semibold text-[#186A60] tabular-nums">F1 +11.8 · 均衡 +8.0</div>
    <p class="!my-0.5 !text-[#4B5B52] leading-snug">相比旧版不染色 M5，M6 宏平均 F1 从 68.8% 提至 80.5%（追平染色 M3），七期均衡分提至 78.5%，分裂期召回提至 77.0%。</p>
  </div>

  <div v-click="2" class="pl-4">
    <div class="font-mono text-base font-semibold text-[#6E4B16] tabular-nums">控制变量拆解（M6a）</div>
    <p class="!my-0.5 !text-[#4B5B52] leading-snug">不加蒸馏的纯自然光对照 M6a 靠高分辨率骨架已将分裂期召回提到 81.2%；再叠加跨模态蒸馏后，总准确率、排序力与边界精度进一步超越染色教师。</p>
  </div>
</div>

<!--
⏱️ 3:35–4:20（45 秒 · 2 次点击）
[进页 → M1] 在 4,840 个完全没见过的测试细胞上逐行验收：实验五同款 M1 虽然总准确率 77.8%，但七期均衡分只有 48.6%，分裂期只抓出 27.8%。
[点击 1 → M2/M3/M4] 加残差、环形损失和预训练后，染色教师 M4 拿到 86.5% 均衡分和 92.0% 分裂期召回。
[点击 2 → M5/M6a/M6] 看最后三行零染色演进：旧版 M5 掉到 70.5% 均衡分；换成高分辨率骨架 M6a 立刻回到 78.7%；加上跨模态蒸馏与虚拟染色后，最底行零染色 M6 在总准确率 81.4%、综合排序 97.4% 和平均偏差 0.19 格三项指标上甚至反超了带荧光的染色教师 M4，同时宏平均 F1 比旧版 M5 高了近 12 分。
-->

---

## 为什么“零染色学生 M6”能在多项指标反超“染色教师 M4”？

<div class="grid grid-cols-[1.45fr_1fr] gap-4 mb-3.5 px-3.5 py-2 bg-[#F2F7F4] border-l-2 border-[#256B4B] rounded-r text-[11px]">
  <div>
    <span class="font-semibold text-[#184D33]">先看清哪赢了：</span>
    <span class="text-[#2D3D34]">总准确率 <b>81.4% vs 80.0%</b> · 综合排序 <b>97.4% vs 97.2%</b> · 平均偏差 <b>0.19 vs 0.20 格</b> · S 期 F1 <b>+5.3 分</b>（即便对比 Colab 同源强教师 81.3% / 97.3% 也追平略超）</span>
  </div>
  <div class="border-l border-[#D2DFD7] pl-3">
    <span class="font-semibold text-[#8A4B12]">也看清哪没赢：</span>
    <span class="text-[#4B443B]">测试集仅 10 张的圆球中期仍依赖荧光（M4 100% vs M6 30%），因此 M4 七期均衡分更高。</span>
  </div>
</div>

<div class="grid grid-cols-2 gap-x-7 gap-y-3.5 text-xs">
  <div class="border-t-2 border-[#256B4B] pt-2.5">
    <div class="flex items-baseline justify-between gap-2 mb-1">
      <span class="font-semibold text-[13px] text-[#18201B]">1. 虚拟染色带来 4,356 倍密集监督</span>
      <span class="font-mono text-[10.5px] text-[#256B4B]">对比 M6a：Acc +3.4%</span>
    </div>
    <p class="!my-0 !text-[#44544C] leading-snug">普通分类每张图只有 1 个标量标签，1,117 万参数容易记住背景噪点。M6 必须逐像素还原 <code>66×66 = 4,356</code> 个核荧光像素（r = 0.991），强迫网络提纯细胞核特征——特征轨迹有序度 <b>0.90</b> 反超染色教师 <b>0.87</b>。</p>
  </div>

  <div v-click="1" class="border-t-2 border-[#186A60] pt-2.5">
    <div class="flex items-baseline justify-between gap-2 mb-1">
      <span class="font-semibold text-[13px] text-[#18201B]">2. 去掉荧光“捷径”，避开染色浓度波动</span>
      <span class="font-mono text-[10.5px] text-[#186A60]">S 期 F1 +5.3 · 前期 +9.9</span>
    </div>
    <p class="!my-0 !text-[#44544C] leading-snug">核荧光亮度极高但存在染色深浅与曝光波动，教师 M4 容易偷懒只看亮度，导致 DNA 连续复制的 <b>S 期</b>召回掉到 63.6%。M6 被迫深挖明场轮廓与暗场颗粒，S 期召回升至 <b>74.1%</b>，间期与前期边界更稳。</p>
  </div>

  <div v-click="2" class="border-t-2 border-[#4A6B82] pt-2.5">
    <div class="flex items-baseline justify-between gap-2 mb-1">
      <span class="font-semibold text-[13px] text-[#18201B]">3. 蒸馏软标签的“降噪正则化”效应</span>
      <span class="font-mono text-[10.5px] text-[#3B596D]">单视角 81.0% 已反超</span>
    </div>
    <p class="!my-0 !text-[#44544C] leading-snug">细胞周期过渡带本就连续渐变，非 0 即 1 的硬标签自带人工切分噪声。教师传给 M6 的是平滑概率分布（如 <code>S 45% / G2 52%</code>），减少边界死记硬背——<b>不加 4 视角旋转</b>时，M6 单次推理已达 81.0% / 0.193 格。</p>
  </div>

  <div v-click="3" class="border-t-2 border-[#B86B1B] pt-2.5">
    <div class="flex items-baseline justify-between gap-2 mb-1">
      <span class="font-semibold text-[13px] text-[#18201B]">4. 四视角 90° 对称平均压低朝向方差</span>
      <span class="font-mono text-[10.5px] text-[#8A4B12]">后期召回 50% → 100%</span>
    </div>
    <p class="!my-0 !text-[#44544C] leading-snug">流式液滴中的活细胞本就 360° 自由翻滚。推理时将 <code>0°/90°/180°/270°</code> 四个视角平均，不增加训练成本就将总准确率从 81.0% 提到 <b>81.4%</b>、综合排序提到 <b>97.4%</b>，把极稀有后期稳住到 100%。</p>
  </div>
</div>

<div v-click="3" class="mt-5 pt-2.5 border-t border-[#E2E8E4] text-[11.5px] text-[#3B4B42]">
  <b>一句话小结：</b>并非“少看一个通道有魔法”，而是<b>像素级虚拟染色正则 + 避开荧光亮度波动 + 软标签降噪 + 旋转对称性</b>共同抬高了整体泛化上限。
</div>

<!--
⏱️ 4:20–5:05（45 秒 · 3 次点击 · 正面回答听众最容易追问的“少了一个通道怎么反而更强？”）
[进页 → 顶部 + 第 1 点] 看到上一页大家一定会问：M6 少看了一个荧光通道，凭什么总准确率、综合排序和平均误差反而超过染色教师 M4？我们先诚实说清边界：在仅 10 张、外观还是圆球的中期上 M4 依然更强；但 M6 在占绝大多数的间期、前期和整体排序上确实赢了，背后有四个可验证的原因。第一是密集监督：普通分类一张图只给 1 个标签，M6 靠虚拟荧光要预测 4,356 个像素，逼出更干净的特征，所以相对同骨架无虚拟染色的 M6a 准确率直接高了 3.4%，特征轨迹有序度 0.90 也超过 M4 的 0.87。
[点击 1 → 第 2 点] 第二是去掉荧光捷径：荧光染料本身有浓淡和曝光波动，M4 容易偷懒只盯亮度，把 DNA 连续复制的 S 期压到 63.6%；M6 被迫用足明场轮廓和暗场颗粒，反而把 S 期拉到 74.1%、前期拉高近 10 个百分点。
[点击 2 → 第 3 点] 第三是蒸馏的经典“青出于蓝”效应：周期过渡带用 0/1 硬标签本身有切分噪声，老师传给学生的柔和概率自带降噪正则化——哪怕不加旋转平均，M6 单视角 81.0% 就已经超过 M4。
[点击 3 → 第 4 点] 第四是物理对称性：细胞在液体里本来就会转圈，把 4 个 90 度视角取平均，进一步压低单角度波动，把排序力推到 97.4%、极稀有后期稳在 100%。
-->

---

## 误差落在哪：7×7 归一化混淆矩阵对比

<div class="ed-img mt-1">
  <img src="/images/fig3_confusion_matrices.png" alt="M1、M4、M5、M6 测试集 7x7 混淆矩阵对比" class="w-full max-h-[308px] object-contain mx-auto" />
</div>

<div class="grid grid-cols-3 divide-x divide-[#DFE7E2] mt-4 text-xs">
  <div class="pr-4">
    <div class="font-semibold text-[#A8242C] mb-1">M1：中期和后期一个没抓到</div>
    <p class="!my-0 !text-[#4B5B52] leading-snug">行是真实阶段，列是模型预测。最左 M1 中期、后期都是 0%，全被占多数的普通细胞吞掉了。</p>
  </div>
  <div v-click="1" class="px-4">
    <div class="font-semibold text-[#8F5408] mb-1">旧不染色 M5：中期错误到处乱飘</div>
    <p class="!my-0 !text-[#4B5B52] leading-snug">第三张 M5 把不少中期细胞误判成了 S 期和 G2 期（跨 2–3 格），末期也漏掉四分之一。</p>
  </div>
  <div v-click="2" class="pl-4">
    <div class="font-semibold text-[#256B4B] mb-1">零染色 M6：偏差严格锁在隔壁 1 格</div>
    <p class="!my-0 !text-[#4B5B52] leading-snug">最右 M6 后期和末期均 100% 抓出，前期升至 78%（高于染色 M4）；即便中期偶有漏判，也 100% 落在紧邻的前期，零跨期乱猜。</p>
  </div>
</div>

<!--
⏱️ 4:15–4:55（40 秒 · 2 次点击）
[进页] 看四张 7×7 混淆矩阵，深蓝越集中在对角线越准。最左实验五 M1 漏光了中期和后期。
[点击 1] 第三张旧版不染色 M5 的中期错误散到了 S 和 G2 期，末期也掉到 75%。
[点击 2] 看最右零染色 M6：后期和末期全部 100% 抓出，前期 78% 甚至高于染色 M4；哪怕中期偶有漏判，也全部落在紧邻的前期，没有一个跨期乱猜，这就是平均误差降到 0.19 格的原因。
-->

---

## 逐期召回对比与 M6 纯自然光梯度热力图

<div class="ed-img mt-1">
  <img src="/images/fig5_optical_ablation_gradcam.png" alt="M4 染色、M5 旧不染色、M6 新不染色柱图与纯自然光 Grad-CAM" class="w-full max-h-[322px] object-contain mx-auto" />
</div>

<div class="grid grid-cols-2 gap-6 mt-3.5 text-xs border-t border-[#E2E8E4] pt-3">
  <div>
    <div class="font-semibold text-[#256B4B] mb-0.5">上方三色柱图：6/7 个阶段追平甚至反超染色教师</div>
    <p class="!my-0 !text-[#44544C] leading-snug">绿色零染色 M6 在 <b>G1（86%）、S（74%）、前期（78%）、后期（100%）、末期（100%）</b>均追平或反超蓝色染色教师 M4；仅剩外形仍是圆球的中期（测试集共 10 张）存在一定差距。</p>
  </div>
  <div v-click="1">
    <div class="font-semibold text-[#18201B] mb-0.5">下方热力图：只看自然光，AI 依然盯紧细胞核</div>
    <p class="!my-0 !text-[#44544C] leading-snug">利用反向传播梯度画热力图（Grad-CAM，修复了原地 ReLU 挂钩报错）。即便彻底去掉荧光染色，M6 的红色关注区依然稳稳落在细胞核与分裂腰部，没有靠背景凑数。</p>
  </div>
</div>

<!--
⏱️ 4:55–5:35（40 秒 · 1 次点击）
[进页] 上方三色柱图直接把染色教师 M4、旧不染色 M5 和新零染色 M6 摆在一起：7 个阶段里，零染色 M6 在 G1、S、前期、后期、末期等 6 个阶段已经追平甚至反超了染色教师，只在测试集仅有 10 张、外观还是圆球的中期上还有提升空间。
[点击 1] 下方是 M6 只看纯自然光时的梯度热力图：虽然没有核荧光高亮，但经过虚拟染色训练后，M6 的注意力红区稳稳落在细胞核和两个正在分开的子核上，证明它真看懂了明暗场里的核纹理。
-->

---

## 摘掉分类器：不染色 512 维特征里的细胞成长轨迹

<div class="ed-img mt-1">
  <img src="/images/fig6_cell_cycle_manifold.png" alt="M6 纯自然光 512 维特征降维后的连续细胞周期轨迹" class="w-full max-h-[322px] object-contain mx-auto" />
</div>

<div class="grid grid-cols-3 divide-x divide-[#DFE7E2] mt-3.5 text-xs">
  <div class="pr-4">
    <div class="font-semibold text-[#18201B] mb-0.5">完全基于零染色特征</div>
    <p class="!my-0 !text-[#4B5B52] leading-snug">摘掉 M6 最后一层 <code>Linear</code> 分类头，只把明场+暗场照片喂给网络，取出 512 维细胞特征。</p>
  </div>
  <div v-click="1" class="px-4">
    <div class="font-semibold text-[#256B4B] mb-0.5">顺序相关 0.90，比染色版更整齐</div>
    <p class="!my-0 !text-[#4B5B52] leading-snug">训练时从未给过坐标或时间点，但降维后 4,000 多个细胞自发排成清晰的连续弯弧，顺序相关性 <b>0.90</b>（超过染色 M4 的 0.87）。</p>
  </div>
  <div v-click="2" class="pl-4">
    <div class="font-semibold text-[#256B4B] mb-0.5">沿弯弧自动还原分裂进度</div>
    <p class="!my-0 !text-[#4B5B52] leading-snug">从生长期 G1 起点沿轨迹测距，无需荧光染色与人工计时，就能排出连续发育进度（相关度 <b>0.69</b>，高于染色版 0.60）。</p>
  </div>
</div>

<!--
⏱️ 5:35–6:10（35 秒 · 2 次点击）
[进页] 为了验证零染色 M6 没在死记标签，我们把最后一层分类器摘掉，只输入纯自然光图，取出倒数第二层的 512 维特征。
[点击 1] 投到二维平面上，4,000 多个陌生细胞自发排成了一条丝滑的彩虹弧线，顺序相关性高达 0.90，甚至比原先带荧光的 M4 还要整齐。
[点击 2] 沿着弧线从 G1 往后量距离，就能无监督还原出连续的细胞发育进度，相关度从 0.60 提到了 0.69。
-->

---

## 测试时不关 Dropout：让不染色模型学会说“我拿不准”

<div class="ed-img mt-1">
  <img src="/images/fig7_uncertainty_ood.png" alt="M6 零染色多次 Dropout 采样的不确定度分布与人机协同曲线" class="w-full max-h-[252px] object-contain mx-auto" />
</div>

<div class="grid grid-cols-[1.18fr_1fr] gap-5 items-center mt-2.5">
  <div>

```python
# src/models.py — 锁死归一化层，测试时故意保持 Dropout 开启连测 12 次
self.eval()
for m in self.modules():
    if isinstance(m, (nn.Dropout, nn.Dropout2d)): m.train()
probs = torch.stack([F.softmax(self(x), -1) for _ in range(12)]).mean(0)
entropy = -(probs * probs.clamp(min=1e-8).log()).sum(-1)  # 分歧越大值越高
```

  </div>
  <div class="flex flex-col gap-2 text-xs">
    <div v-click="1" class="border-l-2 border-[#C82834] pl-3">
      <div class="font-semibold text-[#18201B]">对的稳、错的晃，自动识别疑难样本</div>
      <p class="!my-0.5 !text-[#4B5B52] leading-snug">在零染色 M6 上，清晰判对细胞的 12 次分歧均值仅 <b>0.45</b>，而判错边界细胞立刻跳到 <b>0.65</b>，混入气泡或失焦假图时进一步拉高触发拦截。</p>
    </div>
    <div v-click="2" class="border-l-2 border-[#256B4B] pl-3">
      <div class="font-semibold text-[#18201B]">人机配合：零染色自动准确率 82.1% → 86.7%</div>
      <p class="!my-0.5 !text-[#4B5B52] leading-snug">不用额外训练新模型：只需把最拿不准的 <b>15%</b> 疑难细胞（含不染色最难辨的边界中期）交人工复核，其余 <b>85%</b> 自动判读准确率提升至 <b>86.7%</b>。</p>
    </div>
  </div>
</div>

<!--
⏱️ 6:10–6:50（40 秒 · 2 次点击）
[进页] 实验五学过测试调用 eval() 会关闭 Dropout。我们加了左下 6 行代码：锁死归一化层、故意保持 Dropout 开启把同一张自然光细胞连测 12 次，看 12 次答案分歧有多大。
[点击 1] 判对的细胞 12 次意见一致，分歧只有 0.45；容易看错的边界细胞立刻跳到 0.65，混进气泡假图直接亮灯拦下。
[点击 2] 看右图曲线：只把最拿不准的 15% 交给人工复核，剩下 85% 全自动不染色判读的准确率从 82.1% 升到 86.7%，正好补上极难边界样本的最后一块拼图。
-->

---

## 四个零染色单细胞与气泡假图的实测结果

<div class="ed-img mt-1">
  <img src="/images/case_examples_4panel.png" alt="M6 零染色四个真实测试细胞与气泡假图实测结果" class="w-full max-h-[345px] object-contain mx-auto" />
</div>

<div class="mt-3 pt-2 border-t border-[#E2E8E4] flex items-center justify-between gap-4 text-xs text-[#3C4B43]">
  <span><b>全流程零荧光染色：</b>G1（96.1%） · 中期（93.4%，重建赤道板） · 极稀有末期（92.1%，重建双子核） · 失焦气泡假图（不确定度 1.67 拦截）</span>
  <span class="font-mono text-[11px] text-[#256B4B] shrink-0">outputs/demo_examples/</span>
</div>

<!--
⏱️ 6:50–7:25（35 秒）
看四个 100% 不染色的单细胞实测例子：前三列只输入明场和暗场，第四列是 M6 实时画出来的 AI 虚拟荧光染色。第一行 G1 96.1% 稳过；第二行中期 93.4% 认出，同时从自然光里画出了清晰的赤道板；第三行全库仅 27 张的末期 92.1% 认出并还原出两个分开的子核；第四行失焦气泡假图不确定度高达 1.67，自动拦下。
-->

---

## 工作台实测：零染色实时虚拟荧光与暗室假图拦截

<div class="grid grid-cols-2 gap-5 mt-2">
  <div class="flex flex-col gap-2">
    <div class="ed-img">
      <img src="/images/vue_inspect_light.png" alt="日间模式 M6 零染色识别中期细胞并实时生成 AI 虚拟荧光截图" class="w-full max-h-[296px] object-contain mx-auto" />
    </div>
    <div class="border-l-2 border-[#256B4B] pl-2.5 text-xs">
      <div class="flex items-center justify-between gap-2">
        <span class="font-semibold text-[#18201B]">例 1：零染色识别中期 + 实时 AI 虚拟荧光</span>
        <span class="font-mono text-[10.5px] text-[#5B6C63]">默认 M6 2ch 零染色</span>
      </div>
      <p class="!my-0.5 !text-[#4B5B52] text-[11.5px] leading-snug">只输入明场+暗场：105 毫秒认出中期（93.5%）、低分歧放行，并在载物台实时生成 AI 虚拟核荧光，也可一键切回 M4 染色对照。</p>
    </div>
  </div>

  <div v-click="1" class="flex flex-col gap-2">
    <div class="ed-img">
      <img src="/images/vue_inspect_ood_dark.png" alt="荧光暗室模式拖入气泡假图触发预警截图" class="w-full max-h-[296px] object-contain mx-auto" />
    </div>
    <div class="border-l-2 border-[#C82834] pl-2.5 text-xs">
      <div class="flex items-center justify-between gap-2">
        <span class="font-semibold text-[#18201B]">例 2：暗室模式拦截气泡假图</span>
        <span class="font-mono text-[10.5px] text-[#5B6C63]">example_OOD_bubble_artifact.png</span>
      </div>
      <p class="!my-0.5 !text-[#4B5B52] text-[11.5px] leading-snug">一键切至护眼暗室配色，点选或拖入失焦气泡假图后把握度跌至 38.1%、不确定度升至 1.53，周期环转红提醒人工复核。</p>
    </div>
  </div>
</div>

<!--
⏱️ 7:25–8:05（40 秒 · 1 次点击）
[进页 → 例 1] 我们把零染色 M6 和虚拟荧光解码器做成网页工作台。左图打开默认就是 2 通道零染色 M6：输入中期自然光细胞，105 毫秒认出中期并画出亮金色的 AI 虚拟荧光赤道板，想对比时还能一键切到染色参照 M4。
[点击 1 → 例 2] 右图切到显微镜暗室模式，拖入失焦气泡假图后不确定度升到 1.53、把握度只有 38%，周期环立刻变红拦截。
-->

---

## 工作台实测：300 细胞零染色批量体检与暂停续训

<div class="grid grid-cols-2 gap-5 mt-2">
  <div class="flex flex-col gap-2">
    <div class="ed-img">
      <img src="/images/vue_cytometer_light.png" alt="M6 零染色批量统计 300 个测试细胞并导出 CSV 截图" class="w-full max-h-[282px] object-contain mx-auto" />
    </div>
    <div class="border-l-2 border-[#256B4B] pl-2.5 text-xs">
      <div class="flex items-center justify-between gap-2">
        <span class="font-semibold text-[#18201B]">例 3：300 细胞零染色一键出体检表</span>
        <span class="font-mono text-[10.5px] text-[#5B6C63]">M6 2ch · 导出 CSV</span>
      </div>
      <p class="!my-0.5 !text-[#4B5B52] text-[11.5px] leading-snug">用零染色 M6 一秒内测完 300 个细胞，自动算出生长活跃占比与分裂占比，生成分布柱图和可排序明细表。</p>
    </div>
  </div>

  <div v-click="1" class="flex flex-col gap-2">
    <div class="ed-img">
      <img src="/images/vue_train_light.png" alt="网页端在线调参、暂停存盘与续训截图" class="w-full max-h-[282px] object-contain mx-auto" />
    </div>
    <div class="border-l-2 border-[#256B4B] pl-2.5 text-xs">
      <div class="flex items-center justify-between gap-2">
        <span class="font-semibold text-[#18201B]">例 4：网页在线调参、暂停与续训</span>
        <span class="font-mono text-[10.5px] text-[#5B6C63]">自动保存 4 类断点</span>
      </div>
      <p class="!my-0.5 !text-[#4B5B52] text-[11.5px] leading-snug">选好结构与学习率跑 2 轮后点击暂停：实时绘制双曲线，后台自动保存最优、最新与暂停权重，随时接着训。</p>
    </div>
  </div>
</div>

<div v-click="1" class="mt-3 pt-2 border-t border-[#E2E8E4] flex items-center justify-between text-[11.5px] text-[#4B5B52]">
  <span>工程实现：实验五式单脚本 → Colab GPU 云端训练蒸馏 → 前后端分离显微工作台（FastAPI + Vue 3）</span>
  <span class="font-mono text-[#256B4B] shrink-0">uv run python server.py</span>
</div>

<!--
⏱️ 8:05–8:40（35 秒 · 1 次点击）
[进页 → 例 3] 左图是面向生物实验员的零染色批量统计：1 秒内测完 300 个细胞，自动出增殖指数、分裂指数和可下载表格。
[点击 1 → 例 4] 右图是在线控训台：支持在线改结构与学习率、跑两轮后暂停存盘再续训，也支持把 Colab T4 训好的蒸馏权重直接放进工作台调用。
-->

---

## 总结、局限与后续计划

<div class="grid grid-cols-2 gap-8 mt-4 text-xs">
  <div class="border-t-2 border-[#256B4B] pt-3.5 flex flex-col gap-2.5">
    <div class="text-sm font-semibold text-[#18201B]">我们落地的五项改进</div>
    <p class="!my-0 leading-relaxed"><b>1. 数据与采样</b>：分段拉取省 88% 流量（0.4 秒全库秒开），防泄题切分、360° 旋转增强与温和加权抽样。</p>
    <p class="!my-0 leading-relaxed"><b>2. 损失与骨架</b>：把 7 期循环顺序写进打分规则，去大连接层、改小 ResNet-18 首层保住 4 倍小图细节。</p>
    <p class="!my-0 leading-relaxed"><b>3. 真正免染色（M6）</b>：训练期借染色教师蒸馏 + 虚拟荧光染色（r = 0.991），上线零染色总准确率 <b>81.4%</b>、排序 <b>97.4%</b>、偏差 <b>0.19 格</b>反超染色教师。</p>
    <p class="!my-0 leading-relaxed"><b>4. 可解释与质控</b>：零染色热力图聚焦细胞核、512 维特征还原 0.90 连续轨迹，测试开 Dropout 将自动准确率推到 <b>86.7%</b>。</p>
    <p class="!my-0 leading-relaxed"><b>5. 网页工作台</b>：默认零染色推理 + 实时 AI 虚拟荧光、暗室模式、批量出表与暂停续训。</p>
  </div>

  <div v-click="1" class="border-t-2 border-[#C5A467] pt-3.5 flex flex-col gap-2.5">
    <div class="text-sm font-semibold text-[#18201B]">局限与下一步</div>
    <p class="!my-0 leading-relaxed"><b>极稀有样本少导致波动</b>：测试集里后期仅 2 张、末期 4 张、中期 10 张（M6a 中期 70%、M6 30% 且漏判全在相邻前期）；下一步做 5 折交叉抽考稳定评估。</p>
    <p class="!my-0 leading-relaxed"><b>中期自然光信号本就微弱</b>：中期细胞外形仍是圆球，计划结合多模型融合或海量无标注明场细胞自监督预训练进一步拉升。</p>
    <p class="!my-0 leading-relaxed"><b>跨仪器泛化</b>：目前数据来自同一台成像流式细胞仪，后续补充不同亮度、对比度与死细胞过滤，提高跨实验室可用性。</p>
  </div>
</div>

<div v-click="2" class="mt-5 pt-3 border-t border-[#E2E8E4] flex items-center justify-between gap-4 text-xs text-[#4B5B52]">
  <div class="flex flex-col gap-0.5">
    <span>谢谢聆听，欢迎现场拖拽 <code>outputs/demo_examples/</code> 试测零染色与虚拟荧光 · 李冠烨 · 许辰楠 · 邢艺瀚</span>
    <a href="https://github.com/pi-dal/Introduction-to-Artificial-Intelligence-pre" target="_blank" class="font-mono text-[11px] text-[#256B4B] hover:underline !border-none">
      https://github.com/pi-dal/Introduction-to-Artificial-Intelligence-pre
    </a>
  </div>
  <span class="font-mono text-[#256B4B] shrink-0">uv run python server.py</span>
</div>

<!--
⏱️ 8:40–9:10（30 秒 · 2 次点击，留约 50 秒现场实机演示）
[进页] 总结五项改进：数据采样、环形打分与小图骨架、最关键的跨模态蒸馏与虚拟染色真正实现了“上线零染色”，外加可解释轨迹、假图拦截和网页工作台落地。
[点击 1] 也诚实汇报三点局限：稀有阶段样本极少带来单次切分波动，下一步会补 5 折交叉验证；中期自然光信号微弱会尝试自监督预训练；后续也会扩充跨仪器适配。
[点击 2] 谢谢大家，最后 50 秒欢迎现场挑细胞或假图直接拖进网页工作台试测。
-->

# DMIT 折扣码完整整理：有哪些官方优惠码？怎么用才有效？哪条线路用哪个码？各机房套餐价格一览（洛杉矶/香港/东京全系）

最近有朋友问我，DMIT 的折扣码这么多，网上搜到的码到底哪些还能用？哪些已经过期了？我自己整理了一遍，顺手把各机房的套餐价格、适用条件也一并列出来——这篇就是那份整理的结果。

---

## DMIT 是什么，为什么折扣码这么难找

先说一下背景，省得下面的内容看不懂。

DMIT 是一家做 VPS 的服务商，特点是主打中国优化线路——CN2 GIA、CMIN2、AS9929 这类。洛杉矶、香港、东京三个机房，面向需要国内低延迟访问或者跨境业务的用户。全系 AMD EPYC 处理器，IP 被墙可以每 15 天免费换一次，支持支付宝、微信、PayPal 付款。

它不便宜。这是客观事实。但它的 dmit 折扣码体系也因此显得有价值——用对了，长期下来能省不少。

问题在于：DMIT 的促销码不是常规的"通用一个码走天下"，而是**按线路、按机房、按付款周期分别发码**。洛杉矶 EB 系列的码，香港 Pro 用不了；月付的码，季付不适用。所以你在网上搜到一堆码，拿去用发现一大半报错，不是码过期了，是你用错地方了。

这一点我踩过。下面按照机房整理现在还在用的官方促销码。

---

## 当前可用的 DMIT 官方折扣码汇总

### 洛杉矶（LAX）机房

**LAX Eyeball 系列（CMIN2 线路）：**


LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF


8 折循环优惠，适用于洛杉矶 EB（Eyeball）系列，购买 TINY 及以上配置，选择季付或更长周期才能用。月付不行。续费也是这个折扣价，没有首年坑。

**LAX Tier 1 年付：**


LAX-T1-ANNUALLY-RECUR-30-OFF


7 折循环，LAX T1 TINY 及以上，必须年付。T1 系列是国际线路，没有中国大陆专线优化，但价格便宜，超量后不关机直接限速，大流量场景合适。

---

### 香港（HKG）机房

**HKG Pro 系列（CN2 GIA 线路）：**


202510_HKG_TYO_PRO_20OFF_RECURRING


8 折循环，适用于香港 Premium 和东京 Premium（Pro 系列），季付及以上。这个码是 2025 年 10 月因为 DDoS 事件发的补偿码，目前多个信源显示还在有效期内。

**HKG Tier 1 年付：**


HKG-T1-ANNUALLY-45OFF-RECUR


这个码力度比较大——年付打 55 折，而且会附带配置升级：vCPU 更多、硬盘翻倍、内存多 50%、IO 性能提升。HKG T1 是国际线路，没有中国优化。

**HKG & TYO T1 通用：**


202510_HKG_TYO_T1_30OFF_RECURRING


7 折循环，适用于香港和东京 T1 系列（不含 WEE 最低配），季付及以上。

---

### 东京（TYO）机房

**TYO Pro 系列（CN2 GIA 线路）：**

用上面提到的 `202510_HKG_TYO_PRO_20OFF_RECURRING`，同样适用。

**TYO T1 系列：**


2025-TYO-T1-HI-GSL-NON-MONTHLY-30OFF


7 折，季付及以上，适用于 TYO T1 TINY 及以上配置。


2025-TYO-T1-HI-GSL-MONTHLY-10OFF


9 折，月付可用，适用于 TYO T1 TINY 及以上。T1 系列月付折扣力度小，季付或年付明显更合算。

---

## 怎么用优惠码（操作步骤）

1. 点击下方链接进入 DMIT 官网并选择套餐
2. 加入购物车后，找到 "Apply Promo Code" 输入框
3. 粘贴优惠码（建议复制粘贴，不要手打，大小写敏感）
4. 点击 "Validate Code"，页面价格实时刷新
5. 确认折扣生效后再提交订单

几个注意点：每个账户每次只能用一个优惠码；大多数码每账户限用一次；循环折扣的意思是以后续费也按这个价格算，这点比较实在。

👉 [查看 DMIT 所有套餐与当前促销](https://www.dmit.io/aff.php?aff=13832)

---

## 各机房套餐价格对照表

### 洛杉矶 LAX — Premium（CN2 GIA）系列

三网 CN2 GIA 优化，电信联通去程 CN2，移动去程 CMI，三网回程全走 CN2 GIA。全系 AMD EPYC，SSD 存储，标配 1 IPv4 + 1 IPv6 /64。

**AN4 平台（EPYC 9004）：**

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|--------|------|------|------|
| TINY | 1核 | 2GB | 20GB SSD | 1000GB | 1Gbps | $88.88/年 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=237) |
| Pocket | 2核 | 2GB | 40GB SSD | 1500GB | 4Gbps | $159.98/年 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=238) |
| STARTER | 2核 | 2GB | 80GB SSD | 3000GB | 10Gbps | $29.90/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=239) |
| MINI | 4核 | 4GB | 80GB SSD | 5000GB | 10Gbps | $58.88/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=240) |
| MICRO | 4核 | 4GB | 160GB SSD | 7000GB | 10Gbps | $74.99/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=241) |
| MEDIUM | 6核 | 8GB | 160GB SSD | 15000GB | 10Gbps | $168.88/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=242) |
| LARGE | 8核 | 16GB | 320GB SSD | 25000GB | 10Gbps | $338.88/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=243) |
| GIANT | 12核 | 24GB | 640GB SSD | 50000GB | 10Gbps | $619.99/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=244) |

**AN5 平台（EPYC 9005，更新一代）：**

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|--------|------|------|------|
| TINY | 1核 | 2GB | 20GB SSD | 1000GB | 1Gbps | $119.99/年 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=100) |
| Pocket | 2核 | 2GB | 40GB SSD | 1500GB | 4Gbps | $203.90/年 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=137) |
| STARTER | 2核 | 2GB | 80GB SSD | 3000GB | 10Gbps | $38.90/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=56) |
| MINI | 4核 | 4GB | 80GB SSD | 5000GB | 10Gbps | $76.90/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=58) |
| MICRO | 4核 | 4GB | 160GB SSD | 7000GB | 10Gbps | $99.90/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=81) |
| MEDIUM | 6核 | 8GB | 160GB SSD | 15000GB | 10Gbps | $219.90/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=82) |
| GIANT | 12核 | 24GB | 640GB SSD | 50000GB | 10Gbps | $839.90/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=98) |

---

### 洛杉矶 LAX — Eyeball（CMIN2）系列

电信联通去程 AS9929，移动 CMIN2，三网回程 CMIN2。折扣码 `LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF` 可用，季付起享 8 折循环。

**AN4 平台：**

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|--------|------|------|------|
| TINY | 1核 | 2GB | 20GB SSD | 1500GB | 2Gbps | $88.88/年 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=245) |
| Pocket | 2核 | 2GB | 40GB SSD | 3000GB | 4Gbps | $159.98/年 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=246) |
| STARTER | 2核 | 2GB | 80GB SSD | 5000GB | 10Gbps | $29.90/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=247) |
| MINI | 4核 | 4GB | 80GB SSD | 10000GB | 10Gbps | $58.88/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=248) |
| MICRO | 4核 | 4GB | 160GB SSD | 14000GB | 10Gbps | $74.99/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=249) |
| MEDIUM | 6核 | 8GB | 160GB SSD | 30000GB | 10Gbps | $168.88/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=250) |
| LARGE | 8核 | 16GB | 320GB SSD | 50000GB | 10Gbps | $338.88/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=251) |
| GIANT | 12核 | 24GB | 640GB SSD | 100000GB | 10Gbps | $619.99/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=252) |

**AN5 平台：**

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|--------|------|------|------|
| TINY | 1核 | 2GB | 20GB SSD | 1500GB | 2Gbps | $119.99/年 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=189) |
| Pocket | 2核 | 2GB | 40GB SSD | 3000GB | 4Gbps | $203.90/年 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=190) |
| STARTER | 2核 | 2GB | 80GB SSD | 5000GB | 10Gbps | $38.90/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=191) |
| MINI | 4核 | 4GB | 80GB SSD | 10000GB | 10Gbps | $76.90/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=192) |
| MICRO | 4核 | 4GB | 160GB SSD | 14000GB | 10Gbps | $99.90/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=193) |
| MEDIUM | 6核 | 8GB | 160GB SSD | 30000GB | 10Gbps | $219.90/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=194) |
| GIANT | 12核 | 24GB | 640GB SSD | 100000GB | 10Gbps | $839.90/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=196) |

---

### 洛杉矶 LAX — Tier 1 大流量系列

国际优化线路，无中国大陆专线。超量后不关机，限速到 50Mbps~1Gbps（按套餐定），适合大流量场景。折扣码 `LAX-T1-ANNUALLY-RECUR-30-OFF` 年付 7 折。

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|--------|------|------|------|
| V2C2G | 2核 | 2GB | 40GB SSD | 5000GB | 10Gbps | $14.90/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=169) |
| V2C4G | 2核 | 4GB | 80GB SSD | 10000GB | 10Gbps | $23.90/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=170) |
| V4C4G | 4核 | 4GB | 120GB SSD | 20000GB | 10Gbps | $36.90/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=171) |
| V4C8G | 4核 | 8GB | 160GB SSD | 40000GB | 10Gbps | $52.90/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=180) |
| V8C16G | 8核 | 16GB | 240GB SSD | 80000GB | 10Gbps | $119.90/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=172) |
| V12C24G | 12核 | 24GB | 320GB SSD | 160000GB | 10Gbps | $199.90/月 |  [选择此方案](https://www.dmit.io/aff.php?aff=13832&pid=173) |

---

### 香港 HKG 机房

**HKG Premium（CN2 GIA）：** 电信 CN2 GIA + 联通 AS9929 + 移动 CMI，国内延迟实测普遍在 20–50ms。价格偏高，但这条线路在香港 VPS 里属于质量顶端。用 `202510_HKG_TYO_PRO_20OFF_RECURRING` 季付 8 折。

**HKG Eyeball（CMI 线路）：** 电信联通绕日本 NTT，移动双程 CMI。比 Pro 便宜，适合预算有限但需要香港节点的用户。

**HKG Tier 1：** 国际线路，无中国大陆优化。`HKG-T1-ANNUALLY-45OFF-RECUR` 年付能到 55 折，是这家价格最低的入门选择。

👉 [查看香港机房所有套餐与折扣码优惠价格](https://www.dmit.io/aff.php?aff=13832)

---

### 东京 TYO 机房

TYO Pro：CN2 GIA + AS9929 + CMI，日本到国内三网都有优化，延迟低，适合需要日本节点或亚太低延迟的场景。8 折码：`202510_HKG_TYO_PRO_20OFF_RECURRING`。

TYO T1：国际线路。季付 7 折码：`2025-TYO-T1-HI-GSL-NON-MONTHLY-30OFF`，月付 9 折码：`2025-TYO-T1-HI-GSL-MONTHLY-10OFF`。

TYO 机房目前部分套餐有缺货情况，有需要可以进官网直接看库存状态。

👉 [查看东京机房套餐与折扣码价格](https://www.dmit.io/aff.php?aff=13832)

---

## 按需求快速选对套餐

说实话，DMIT 套餐线条多，新手进官网第一次看确实容易懵。我把常见需求对应的选择梳理一下：

- **科学上网 / 搭建个人代理，看重稳定性和速度**：洛杉矶 LAX.Pro（CN2 GIA）或 LAX.EB（CMIN2），后者便宜一些，用 8 折码之后价格差距不大
- **建站，用户主要在国内访问**：香港 HKG.Pro 或 HKG.EB，延迟最低；洛杉矶也可以，访问速度稍慢但价格低
- **大流量场景，预算有限，不在意国内优化**：LAX.T1 系列，超量限速不关机，年付加 7 折码最划算
- **需要日本节点，东亚业务落地**：TYO.T1 年付加 7 折码，$36.9 年付起，性价比高
- **极端低延迟，要求最好的香港线路**：HKG.Pro，价格偏高但 CN2 GIA 的稳定性在同机房里属于顶配，用 `HKG-T1-ANNUALLY-45OFF-RECUR` 可以在 T1 预算买到升级配置

---

## 关于 DMIT 折扣码的几个使用习惯

一个是付款周期。DMIT 大部分折扣码只对季付或年付有效，月付基本享受不到。如果要用码，入手前先确认付款周期。

另一个是循环折扣。DMIT 折扣码的一个特点是"续费同价"——如果优惠码标注 RECURRING，续费也按这个折扣价格走，不存在"第一年便宜第二年恢复原价"的情况，这点买长期服务器的时候要算进去。

还有退款政策：3 天内、流量使用不超 30GB 的情况下，支持无理由全额退款。30 天内可以按剩余时长退款到账户余额（免手续费）或原路退回（可能扣手续费）。

👉 [立即以折扣价入手 DMIT VPS](https://www.dmit.io/aff.php?aff=13832)

---

## 常见问题 FAQ

**Q：dmit 折扣码区分大小写吗？**

区分。复制粘贴最稳，手打容易出错导致优惠码无效。

**Q：我是老用户，还能用这些折扣码吗？**

大多数码只对新订单有效，老订单续费一般不能补加优惠码。但循环折扣的优惠码，你当时入手时用了，续费会自动按折扣价算，不需要再输入一次。

**Q：折扣码放进去提示无效是什么情况？**

几个可能：一是这个码不适用于你选的套餐系列（比如 T1 的码用在 Pro 上）；二是付款周期不对（月付码不适用于季付，反过来也一样）；三是这个账户已经用过这个码了。建议对照每个码的适用条件再检查一遍。

**Q：香港 Pro 和洛杉矶 Pro 差在哪里，值不值得多花钱选香港？**

香港离国内近，延迟低得多——实测洛杉矶到国内大概 150–180ms，香港通常 20–50ms。如果业务对延迟敏感，或者主要是国内用户访问，香港值得。如果延迟不是瓶颈，洛杉矶价格低不少。

**Q：各套餐价格会变吗？**

会。DMIT 官方明确表示保留随时调价的权利，但在购买周期内价格锁定不变。上面的价格基于近期官网数据，下单前建议直接进官网确认当前价格。

**Q：超量之后会不会直接停机？**

T1 和大流量系列超量后不停机，自动切换到限速模式（50Mbps–1Gbps 不等）。Pro 和 EB 系列的超量政策请以官网套餐说明为准。

---

总结就一句话：如果你已经确定要买 DMIT，用对折扣码能省 20%–45% 不等，季付或年付才能触发大部分优惠，续费同价这点长期算下来差距挺明显。

👉 [前往 DMIT 官网选套餐，领取当前最优惠价格](https://www.dmit.io/aff.php?aff=13832)

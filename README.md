# CN2 GIA VPS 选购避坑清单与自查手册

面向中国大陆访问场景的优化线路 VPS（CN2 GIA、AS9929、CMIN2）实用对照表、路由自查命令与退款政策速查。

> 在线工具与每 30 分钟自动更新库存：
> - 实时库存监控：<https://cn2vpspingce.com/monitor/stock/>
> - 真假 CN2 GIA 鉴别器（纯浏览器本地解析，不上传 IP）：<https://cn2vpspingce.com/tools/cn2-checker/>
> - VPS 两年总成本计算器：<https://cn2vpspingce.com/tools/total-cost/>
> - 七家总览与评测：<https://cn2vpspingce.com/>

---

## 一、七家主流优化线路服务商对照（原币核价与退款）

以下按官网原币种整理（2026-12 核对），不混排裸数字；具体实时库存与结账价格以官网为准。

| 服务商 | 代表套餐 | 原币标价与账期 | 退款政策 | 注意事项 |
|---|---|---|---|---|
| 搬瓦工 | SPECIAL 40G KVM PROMO V5 (CN2 GIA-E) | USD 299.99/年（季付 USD 89.99，无月付） | 30 天条件退款 | 3 核 2 GB / 40 GB SSD / 2000 GB @ 2.5 Gbps，同池可切机房 |
| DMIT | LAX.AS3.Pro.TINY (Premium) | USD 11.90/月（AN5 MINI USD 87.90/月） | 3 天 ≤30 GB 全退，30 天按比例退（同系限 3 次、续费不退） | 区分 AS3 建设期与 AN5 主力平台；香港 Pro 为 USD 39.90/月 |
| 丽萨主机 | 美西 CERA CN2 基础版 | CNY 50.00/月（9929 双 ISP CNY 68.00/月） | 48 小时无条件退款 | 人民币结算；美西 CERA 为回程 CN2 GIA |
| VMISS | US.LA.TRI.Basic | CAD 8.00/月 | 3 天 ≤10 GB 可退（扣 CAD 1，信用卡再扣 5%） | TRI 与 CN2/9929/CMIN2 为独立分类，勿混买 |
| V.PS | Frankfurt EPYC Grit | EUR 15.95/月 | 14 天 ≤10 GB 可退（每账号限 1 次，加密/续费/闪购不退） | 价格不含 VAT；亚太 SIN/NRT 月付另收 €50 开通费 |
| HostDare | CSSD1 (China Optimized) | USD 60.99/年（无月付） | 3 天条件退款 | 1 核 1 GB / 25 GB NVMe / 500 GB @ 50 Mbps |
| 绿云 | CN Premium Optimized Mini | USD 25.00/月 | 官方明示本产品线不退款 | 仅东京、新加坡两个机房 |

完整对比见：
- [搬瓦工对比 DMIT](https://cn2vpspingce.com/compare/bandwagonhost-vs-dmit/)
- [DMIT 对比 V.PS](https://cn2vpspingce.com/compare/dmit-vs-v-ps/)
- [支持月付的优化线路 VPS 对比](https://cn2vpspingce.com/guide/monthly-cn2-vps/)

---

## 二、常见中国优化线路 ASN 速查

| 运营商 | 线路名称 | 常见 ASN | 备注 |
|---|---|---|---|
| 中国电信 | 163 普通国际出口 | AS4134 | 晚高峰易拥塞 |
| 中国电信 | CN2 GT | AS4134 + AS4809 | 省级先走 163，再进 CN2 |
| 中国电信 | CN2 GIA | AS4809 | 全程精品商业网，晚高峰稳态较好 |
| 中国电信 | CTGNet | AS23764 | 电信国际商业优化方向 |
| 中国联通 | 169 / 4837 | AS4837 | 联通普通民用国际骨干 |
| 中国联通 | AS9929 (CUII) | AS9929 | 联通精品网 |
| 中国移动 | CMI | AS58453 | 移动国际出口 |
| 中国移动 | CMIN2 | AS58807 | 移动新一代精品网 |

> 提醒：只看到 `AS4809` 或 `59.43.x.x` 不能直接断定全程 CN2 GIA（GT 也会经过 59.43），必须同时看**去程和回程两个方向**。

---

## 三、MTR 双向路由自查命令

Linux / macOS（采集回程或去程）：

```bash
# 查看 100 周期完整路由与丢包统计（含 ASN）
mtr -r -c 100 -z -n 目标IP或域名
```

Windows（PowerShell / CMD）：

```powershell
tracert -d 目标IP或域名
```

把输出结果直接粘贴到 [真假 CN2 GIA 在线鉴别器](https://cn2vpspingce.com/tools/cn2-checker/)（浏览器本地解析，不上传任何 IP 或日志），即可按去程/回程分栏识别 ASN。

完整图文教程：[MTR 与 Looking Glass 自查教程](https://cn2vpspingce.com/tutorial/mtr-looking-glass/)

---

## 四、下单前避坑清单

1. **先算两年总账，别只看首期低价**：区分月付、季付、年付折月价与续费同价条款。
2. **先查退款红线**：比如绿云 CN Premium 明确不退款，V.PS 加密货币与闪购不退款。
3. **开机先停跑大流量**：遇到晚高峰异常或买错系列，先确认流量未超退款阈值再发工单。
4. **先测 IP 与路由**：开机先查 IP 干净度与三网去回程，再迁入正式业务。

更多资料见 [CN2 VPS 评测网](https://cn2vpspingce.com/) · [Telegram 补货频道](https://t.me/cn2vpspingce)

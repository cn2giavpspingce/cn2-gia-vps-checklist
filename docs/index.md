# CN2 GIA VPS 选购与核验清单

本清单由 [CN2 VPS 评测网](https://cn2vpspingce.com/) 维护，用于在购买中国线路优化（CN2 GIA / AS9929 / CMIN2）VPS 前快速核对路由、隐藏费用与退款条款。

## 1. 线路核验

- **电信方向**：重点确认回程是否走 `AS4809`（CN2 GIA），警惕混走 `202.97.*.*`（163 骨干）的 CN2 GT。
- **联通方向**：关注 `AS9929` 回程表现。
- **移动方向**：关注 `CMIN2`（`AS58807`），并确认 IPv6 是否同走优化路径。
- **工具辅助**：可使用纯前端本地解析工具 [CN2 GIA 路由鉴别器](https://cn2vpspingce.com/tools/cn2-checker/)（不上传任何 IP 或日志）。

## 2. 账单与隐性成本

- **税费**：部分欧洲商家（如 V.PS）标价不含 VAT，结账以账单地址计算为准。
- **开通费**：部分亚洲月付方案另收一次性开通费（如 V.PS 新加坡/东京部分月付机型另收 €50）。
- **周期成本**：跨币种（USD / CAD / EUR / CNY）对比时，建议使用 [两年总成本计算器](https://cn2vpspingce.com/tools/total-cost/)。

## 3. 退款条款速查（部分代表）

| 商家 | 退款核心口径 |
| --- | --- |
| 丽萨主机 | 48 小时无条件退款 |
| DMIT | 3 天内且用量 ≤ 30 GB 全退；30 天内按剩余价值比例退（同系超 3 次或续费不退） |
| VMISS | 3 天内且用量 ≤ 10 GB 可退（扣 CAD 1，信用卡再扣 5%，加密仅退余额，同机房已有机器不退） |
| V.PS | 14 天内可退（每账号限 1 次，用量 ≤ 10 GB；加密、银行转账、续费、闪购不退） |
| 绿云 | 全系不可退款 |

> 下单前仍请以各家官网最新服务条款（ToS）为准。

## 4. 在线参考

- [CN2 GIA 选购避坑总手册](https://cn2vpspingce.com/guide/how-to-choose/)
- [7 家实时库存监控（30 分钟巡检）](https://cn2vpspingce.com/monitor/stock/)
- [VPS 线路与预算推荐器](https://cn2vpspingce.com/tools/chooser/)
- [Telegram 补货频道](https://t.me/cn2vpspingce)

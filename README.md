# PawLink · 猫呼吸监测原型

给猫咪做的静息呼吸率（RR）家庭监测项目：一块指甲盖大的开发板 + 500 元预算 + 三周时间，先在自己身上跑通算法，再上猫。

🌐 在线阅读：<https://pawlink.longye.site>

## 文档

| 文档 | 内容 |
|------|------|
| [Doc 02 · 动手指南](https://pawlink.longye.site/) (`index.html`) | 500 元做一个能验证的原型：预算、采购清单、21 天步骤、判定标准、安全须知 |
| [Doc 01 · 硬件术语入门](https://pawlink.longye.site/hardware-basics) (`hardware-basics.html`) | 写给第一次碰物联网、但会写代码的人，硬件黑话对照日常直觉 |

## 为什么做这件事

市面上的宠物智能项圈都在卖 GPS 定位，健康监测只是附赠。真正有临床价值的指标是**静息呼吸率**——猫最常见的心脏病（肥厚型心肌病 HCM）的家庭监测就靠它，而现在主人只能用眼睛盯着数。这个原型要验证的是：能不能用低成本传感器自动、连续地测出来。

## 部署

纯静态站点，部署在 Cloudflare Workers Static Assets：

```bash
wrangler deploy
```

自定义域名 `pawlink.longye.site` 已在 `wrangler.jsonc` 中配置。

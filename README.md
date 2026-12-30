# WQJXC · 进销存管理系统

[![GitHub stars](https://img.shields.io/github/stars/zybkpro/WQJXC?style=social)](https://github.com/zybkpro/WQJXC/stargazers)
[![Demo](https://img.shields.io/badge/demo-GitHub%20Pages-53c9ff)](https://zybkpro.github.io/WQJXC/)

> **关键词：** 进销存 · 本地优先 · 订单预占 · 审核红冲 · 资金与利润表 · 手机扫码盘点 · Electron · Vue3 · SQLite

把进货、卖货、存货管成一本看得清的明白账：桌面主机 + 局域网 H5 同库；最新 V1.3.0 支持采购/销售订单、库存预占与采购在途、单据审核/反审核/红冲、自定义角色权限、手机扫码盘点与业务附件。

## 在线演示

- 官网落地页：[GitHub Pages](https://zybkpro.github.io/WQJXC/)
- 安装包下载：[百度网盘](https://pan.baidu.com/s/1e5Z8mkGFEiE33ravEh8sWA?pwd=ws9z)（提取码 ws9z；首次启动可先开启 15 天体验版，正式激活码关注公众号「资源宝库Pro」发送「进销存」获取）

## 预览

![WQJXC 经营总览](./docs/preview.png)

[▶ 在线体验：产品介绍页](https://zybkpro.github.io/WQJXC/)

## 核心功能（V1.3.0）

- **经营总览与专题分析**：销售/采购/毛利/库存/应收应付一屏看完，图表与 KPI 下钻到明细与原始单据
- **订单管理**：采购/销售订单，草稿 → 待审核 → 待执行 → 部分完成/已完成，分批到货/发货自动生成入库/出库单
- **库存预占与采购在途**：销售订单审核后预占库存，台账分「订单预占 / 可用库存」；补货计划扣减采购在途
- **单据全流程**：草稿、审核模式、审核通过/驳回、反审核、红冲、作废；合同送货单等业务附件
- **资金与利润表**：资金账户、日常收支、账户转账、资金流水；经营利润表（毛利 − 费用 + 其他收入）
- **往来对账与账龄**：客户/供应商对账单可打印导出，账龄分档分析，期初建账
- **基础资料与快捷开单**：商品条码、主辅单位换算、历史成交价、批量导入
- **协作与移动**：自定义角色权限、打印模板（A4/A5/80mm）、手机 H5 扫码盘点、手动/自动备份

## 适用场景

- 中小商贸、门店、批发经销、小型加工企业（商品几十到几千种）
- 希望数据落在自己电脑或内网，不想搭云服务器
- 老板、仓管、采购、销售分权限协作，现场扫码盘点

暂未做（V2.0 规划）：移动加权平均成本、批次与保质期、序列号、多账套多门店、云端同步。

## Star

如果这个项目对你有帮助，欢迎点个 **Star** ⭐ 支持一下。

## 部署

### GitHub Pages

`https://zybkpro.github.io/WQJXC/`

推送到 `main` 后 Actions 自动部署静态站（`site/`）；Settings → Pages → Source = GitHub Actions。

### 安装包

体积较大的 `.zip` / `.dmg` / `.exe` 不进入 git 历史，安装包通过 [百度网盘](https://pan.baidu.com/s/1e5Z8mkGFEiE33ravEh8sWA?pwd=ws9z) 分发。

## 说明

本仓库用于托管产品官网落地页与文档；软件源码与版本迭代在 Gitee 仓库维护。

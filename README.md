# 基于SpringBoot+Vue的智能进销存管理系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向中小型商贸与流通企业日常运营场景的智能进销存管理系统，针对传统台账难协同、多仓库存账实不符、退货调拨手工核算易错及应收应付对账滞后等痛点，将商品规格档案、采销退货、多仓库位调拨、组装拆分、财务核销与套打输出整合于统一平台，构建“基础档案—采销作业—仓储调拨—财务核销—审计分析”的进销存闭环。

系统采用 Spring Boot + Vue 3 + TypeScript 前后端分离架构，结合 JWT 与角色权限控制实现管理员与业务员协同隔离；内置库存流水自动回写、组装拆分库存联动、操作日志审计及数据备份规则，并配备 ECharts 经营看板，适合作为毕业设计、课程设计与企业 ERP 实践参考。

## 主要功能模块

- **认证鉴权与动态权限**：支持管理员与业务员登录，基于 JWT 令牌与角色权限配置实现菜单动态隔离，并对关键业务操作自动留存审计日志
- **商品规格与往来档案**：支持商品多规格属性配置、分类管理及客户、供应商往来单位档案维护，为采购与销售开单提供标准主数据
- **采购入库与退货管理**：支持开具采购订单并跟踪入库状态，采购退货单同步联动库存扣减与出入库流水记录，确保采购账务清晰
- **销售出库与退货回写**：支持创建销售订单并校验可用库存防超卖，销售出库及客户退货自动回写对应仓库库存并生成库存变动流水
- **多仓库库位与调拨作业**：支持多仓库及精细化库位维护，实现库存台账查询以及跨仓跨库位调拨单据流转，精准掌握货品分布位置
- **商品组装与拆解管理**：支持组合商品的组装与拆分记录登记，自动按配比扣减原料库存并增加成品库存，满足商贸加工流通需求
- **应收应付账款与核销**：基于采购与销售单据生成应收应付账单记录，支持登记收付款流水、核销账款余额及关联开票明细跟踪
- **单据套打模板配置**：内置打印模板管理功能，支持管理员自定义采购、销售等业务单据的打印排版样式并实现标准单据套打输出
- **系统参数与数据备份**：提供全局业务参数配置及数据库备份还原管理能力，管理员可随时巡检操作日志并保障企业核心业务数据安全
- **双端经营可视化看板**：基于 ECharts 构建管理员与业务员差异化仪表盘，直观呈现采购销售走势、库存分布及资金往来汇总指标

## 技术架构

- **后端**：Spring Boot 2.6.13 + MyBatis-Plus + JWT + Knife4j + Lombok
- **前端**：Vue 3.5 + TypeScript + Vue Router + Pinia + Element Plus + Vite 8 + ECharts
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartpsi/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartpsi/%E4%B8%9A%E5%8A%A1%E5%91%98%E4%BB%AA%E8%A1%A8%E7%9B%98.png" alt="业务员仪表盘" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartpsi/%E5%95%86%E5%93%81%E7%AE%A1%E7%90%86.png" alt="商品管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartpsi/%E9%87%87%E8%B4%AD%E7%AE%A1%E7%90%86.png" alt="采购管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartpsi/%E9%94%80%E5%94%AE%E7%AE%A1%E7%90%86.png" alt="销售管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartpsi/%E5%BA%93%E5%AD%98%E6%9F%A5%E8%AF%A2.png" alt="库存查询" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartpsi/%E7%94%A8%E6%88%B7%E7%AE%A1%E7%90%86.png" alt="用户管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartpsi/%E7%AE%A1%E7%90%86%E5%91%98%E4%BB%AA%E8%A1%A8%E7%9B%98.png" alt="管理员仪表盘" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartpsi/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartpsi/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartpsi/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）

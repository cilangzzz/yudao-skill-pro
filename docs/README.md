# 芋道源码模块文档索引

> 基于 `author-build-project-docs` 工作流的 phase-5-business 规范生成，每个模块由独立子 agent 分析对应模块知识提取；模块知识已整合进 `docs/modules/` 各模块文档（含 code-patterns.md 代码模式文档）。

## 文档结构

每个模块文档包含：
- **README.md** — 模块概述、核心功能点、API 索引、数据模型概览、设计模式、依赖关系
- **api-{domain}.md** — 按业务域拆分的 API 详情（接口路径、参数、返回值、业务逻辑）
- **data-model.md** — 完整数据模型（表结构、字段定义、ER 关系）
- **code-patterns.md** — 模块代码模式文档（15 个模块，fms/oa/hrm/pms 暂无）
- **pitfalls.md** — 已知踩坑点和注意事项（全部 19 个模块均已具备）

## 模块索引

| 模块 | 说明 | 核心功能 | API 域数 | 文件数 | 文档路径 |
|-----|------|---------|---------|--------|---------|
| **system** | 系统管理 | 用户、角色、权限、部门、租户、字典 | 14 | 18 | [docs/modules/system/](system/README.md) |
| **infra** | 基础设施 | 文件、配置、定时任务、日志、代码生成、SSE 推送 | 9 | 13 | [docs/modules/infra/](infra/README.md) |
| **pay** | 支付 | 订单、退款、钱包、转账、渠道、通知、APP 端支付 | 9 | 13 | [docs/modules/pay/](pay/README.md) |
| **member** | 会员 | 用户、等级、积分、签到、地址、标签、APP 端接口 | 9 | 13 | [docs/modules/member/](member/README.md) |
| **mall** | 商城 | 商品(SPU/SKU)、订单、促销、客服、装修、统计 | 28 | 32 | [docs/modules/mall/](mall/README.md) |
| **crm** | CRM | 客户、线索、商机、合同、回款、统计 | 12 | 16 | [docs/modules/crm/](crm/README.md) |
| **erp** | ERP | 采购、销售、库存、财务、产品、Excel 批量导入 | 6 | 10 | [docs/modules/erp/](erp/README.md) |
| **bpm** | 工作流 | 模型、流程定义、实例、任务、表单、HTTP 请求配置、读写分离服务架构 | 4 | 8 | [docs/modules/bpm/](bpm/README.md) |
| **iot** | 物联网 | 设备、产品、物模型、规则、OTA、告警、设备影子、产品脚本调试、IoTDB 时序存储、Modbus 接入、OPC UA 双端接入 | 9 | 13 | [docs/modules/iot/](iot/README.md) |
| **mp** | 公众号 | 账号、用户、消息、素材、菜单、自动回复 | 9 | 13 | [docs/modules/mp/](mp/README.md) |
| **report** | 报表 | GoView 项目、数据查询、积木报表、UReport2 中国式报表、AJ-Report 大屏/数据报表（Excel/Word/PDF）/打印模板 | 5 | 9 | [docs/modules/report/](report/README.md) |
| **im** | 即时通讯 | 单聊、群聊、消息收发、撤回、已读、RTC 通话、表情、频道 | 7 | 11 | [docs/modules/im/](im/README.md) |
| **mes** | 制造执行 | 主数据、排班、设备、工装、生产、质检、仓库 | 8 | 12 | [docs/modules/mes/](mes/README.md) |
| **wms** | 仓储管理 | 仓库、物料、库存、入库、出库、调拨、盘点 | 4 | 8 | [docs/modules/wms/](wms/README.md) |
| **fms** | 财务管理 | 账套、凭证、账簿、三大报表、期末结账 | 6 | 9 | [docs/modules/fms/](fms/README.md) |
| **oa** | 办公自动化 | 日程、公告、考勤、公文、云盘、邮箱、审批流 | 22 | 25 | [docs/modules/oa/](oa/README.md) |
| **hrm** | 人力资源 | 员工档案、招聘、考勤、薪资、社保、绩效 | 9 | 12 | [docs/modules/hrm/](hrm/README.md) |
| **pms** | 项目管理 | 项目、迭代、工作项、看板、工时、知识库 | 8 | 11 | [docs/modules/pms/](pms/README.md) |
| **ai1** | AI Agent (Spring AI) | Agent 编排、流式会话、知识库 RAG、MCP、SKILL、工作流、长期记忆、用量统计、短剧创作、多模态生成、语音（ASR/OCR/TTS） | 11 | 15 | [docs/modules/ai1/](ai1/README.md) |

**合计: 19 个模块 / 261 个文档文件**

## 模块依赖关系

```
system (系统管理) ← 几乎所有模块都依赖
  │   └── 依赖: infra (ConfigApi、WebSocketSenderApi/SseSenderApi 推送)
  │
  ├── infra (基础设施) ← 大部分模块（含 system 本身）
  │
  ├── pay (支付) ← mall
  │   └── 依赖: system (用户/租户)
  │
  ├── member (会员) ← mall
  │   └── 依赖: system (用户), infra (文件)
  │
  ├── mall (商城)
  │   └── 依赖: system, member, pay, infra + 内部子模块 (product/trade/promotion/statistics)
  │
  ├── crm (CRM)
  │   └── 依赖: system (用户/部门), infra (文件), bpm (审批流)
  │
  ├── erp (ERP)
  │   └── 依赖: system (用户/部门)
  │
  ├── bpm (工作流) ← crm, oa, hrm
  │   └── 依赖: system (用户/角色), Flowable 引擎
  │
  ├── iot (物联网)
  │   └── 依赖: system (租户)
  │
  ├── mp (公众号)
  │   └── 依赖: system (用户), infra (FileApi 素材上传), WxJava SDK
  │
  ├── im (即时通讯)
  │   └── 依赖: system (用户), infra (文件)
  │
  ├── mes (制造执行)
  │   └── 依赖: system (用户/角色)
  │
  ├── wms (仓储管理)
  │   └── 依赖: system (用户)
  │
  ├── fms (财务管理)
  │   └── 依赖: system (用户/部门), infra (文件)
  │
  ├── oa (办公自动化)
  │   └── 依赖: system, infra, bpm (流程审批)
  │
  ├── hrm (人力资源)
  │   └── 依赖: system (用户/部门), bpm (请假审批)
  │
  ├── pms (项目管理)
  │   └── 依赖: system (用户/权限), infra (文件)
  │
  ├── ai1 (AI Agent-Spring AI)
  │   └── 依赖: system (用户), infra (文件), Spring AI (OpenAI 兼容) + Milvus + MCP SDK
  │
  └── report (报表)
      └── 依赖: system (用户)（数据查询为 JdbcTemplate 直查，不经 infra）
```

## 数据模型统计

| 模块 | 表数量 | 关键表 |
|-----|--------|--------|
| system | 32 | admin_user, system_role, system_menu, system_dept, system_tenant |
| infra | 16 | infra_file, infra_config, infra_job, infra_api_access_log |
| pay | 14 | pay_order, pay_refund, pay_wallet, pay_channel |
| member | 11 | member_user, member_level, member_point |
| mall | 49 | product_spu, product_sku, trade_order, promotion_coupon |
| crm | 21 | crm_customer, crm_contract, crm_business, crm_clue |
| erp | 33 | erp_purchase_order, erp_sale_order, erp_stock, erp_finance |
| bpm | 8 | bpm_category, bpm_form, bpm_process_definition_info, bpm_user_group（自建 8 张；Flowable 引擎另有 8 张自建表） |
| iot | 22 | iot_device, iot_product, iot_thing_model |
| mp | 8 | mp_account, mp_user, mp_message, mp_menu |
| report | 8 | report_go_view_project, report_ureport_file, report_aj_report, report_aj_data_set, report_aj_data_set_param, report_aj_data_set_transform, report_aj_data_source, report_aj_share |
| im | 17 | im_private_message, im_group, im_friend, im_channel, im_rtc_call |
| mes | 133 | mes_pro_work_order, mes_pro_task, mes_md_item, mes_qc_iqc, mes_wm_material_stock |
| wms | 16 | wms_inventory, wms_receipt_order, wms_shipment_order, wms_item, wms_warehouse |
| fms | 30 | fms_account_set, fms_voucher, fms_voucher_entry, fms_subject, fms_closing |
| oa | 48 | oa_announcement, oa_leave_apply, oa_meeting_room_booking, oa_vehicle_apply, oa_mail_message |
| hrm | 50 | hrm_employee, hrm_recruit_candidate, hrm_salary_month_record, hrm_insurance_month_record, hrm_performance_plan |
| pms | 33 | pms_project, pms_iteration, pms_work_item, pms_knowledge_library |
| ai1 | 37 | ai1_agent, ai1_session, ai1_session_message, ai1_provider, ai1_model, ai1_knowledge_base, ai1_drama_project |

## 生成方式

每个模块由独立子 agent 并行分析，遵循 `F:\templates\software-dev-ai-workflow\0.0-通用skill\author-build-project-docs` 的 phase-5-business 规范：
1. 读取 `docs/{module}/` 下的模块文档（含 `code-patterns.md` 代码模式文档）
2. 提取模块概述、功能点、API、数据模型、设计模式
3. 生成 README.md（索引）+ api-{domain}.md（详情）+ data-model.md + pitfalls.md

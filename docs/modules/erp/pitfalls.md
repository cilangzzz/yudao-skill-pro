# 注意事项与已知坑点

> 使用 erp 模块时的常见问题、易踩坑点和最佳实践。

## 1. 多租户相关

### 1.1 erp 表在 DB 层默认参与租户隔离，新建表必须带 tenant_id 列

**问题**: 给 erp 模块新增业务表（DO 继承 BaseDO）后，运行期 SQL 直接报 `Unknown column 'tenant_id'`；或误以为"DO 没有 tenantId 字段 = 无租户隔离"而写出跨租户统计逻辑。

**原因**: `yudao-spring-boot-starter-biz-tenant` 的 `TenantDatabaseInterceptor#computeIgnoreTable` 对所有 MyBatis-Plus 注册过的表生效：只有标注 `@TenantIgnore` 的实体才跳过租户改写，其余（含仅继承 BaseDO 的实体）一律由 `TenantLineInnerInterceptor` 自动追加 `tenant_id = ?` 条件、INSERT 自动填充租户号。erp 模块 33 个 DO 全部继承 BaseDO 且模块内无一处 `@TenantIgnore`，即 erp 全部表在 DB 层按租户过滤，DO 不映射 tenantId 字段只是不读写该列。

**解决**:

```java
// 新建 erp 表时，DDL 必须包含 tenant_id 列（建议联合索引前缀）
// 确认无需租户隔离的表，显式在 DO 上标注：
@TenantIgnore
@TableName("erp_xxx_global")
public class ErpXxxGlobalDO extends BaseDO { ... }
```

### 1.2 statistics 域 XML 手写租户条件：${} 拼接 + 无上下文时过滤被跳过

**问题**: 统计接口（`ErpPurchaseStatisticsMapper.xml` / `ErpSaleStatisticsMapper.xml`）在异步线程、定时任务等无租户上下文的场景下租户过滤整体缺失；且租户号经 `${}` 字符串拼接，不走预编译。

**原因**: `getPurchasePrice` 等语句手写了

```xml
<if test="@cn.iocoder.yudao.framework.tenant.core.context.TenantContextHolder@getTenantId() != null">
    AND tenant_id = ${@cn.iocoder.yudao.framework.tenant.core.context.TenantContextHolder@getTenantId()}
</if>
```

`${}` 是纯文本替换（不走 `#{}` 参数绑定）；`getTenantId()` 为 null 时 `<if>` 直接跳过，过滤条件消失。

**解决**: 在 Service 层将 `TenantContextHolder.getTenantId()` 作为方法参数传入，XML 改用 `#{}` 占位符；异步/定时任务中调用统计前用 `TenantUtils.execute(tenantId, ...)` 设置上下文，避免依赖 OGNL 静态调用。

## 2. Redis 相关

### 2.1 单号生成依赖 Redis INCR，存在跳号、重复与 key 永不过期风险

**问题**: 单据号（`CGDD`/`XSCK`/`QTRK` 等前缀）出现跳号；Redis 数据丢失后理论上可生成重复单号，被 `selectByNo` 兜底拦截时用户看到"生成单号失败，请重新提交"。

**原因**: `ErpNoRedisDAO#generate` 中 `increment(key)` 与 `expire(key, 1天)` 是两条独立命令，中途宕机则 key 永不过期；计数器在 Redis，DB 事务回滚不会回滚 INCR（跳号）；Redis 未持久化重启后计数回退，依赖各 Service 创建单据后的 `selectByNo` 唯一性校验兜底（抛 `PURCHASE_ORDER_NO_EXISTS` 等）。

**解决**: 跳号业务无害可接受；Redis 必须开启持久化；increment 与 expire 可用 Lua 脚本保证原子。若业务要求严格连续单号，改为数据库号段表 + 行锁方案，勿用 Redis 自增。

## 3. 事务与并发相关

### 3.1 库存变更"查-校-改"竞态：台账结存 totalCount 失真 + 首插重复行

**问题**: 并发审核出入库时，`erp_stock_record.total_count`（变动后结存）与真实库存不一致；同产品同仓库首次入库并发时可能产生两条 `erp_stock` 行，之后 `selectOne` 抛 `TooManyResultsException`。

**原因**: `ErpStockServiceImpl#updateStockCountIncrement` 先 `selectByProductIdAndWarehouseId` 读旧值、在 Java 内存校验 `stock.getCount().add(count) < 0`，再执行 `ErpStockMapper#updateCountIncrement`（带 `count >= abs` 条件的原子 UPDATE，不足时 updateCount=0 抛 `STOCK_COUNT_NEGATIVE2`）——扣减本身有 DB 条件兜底，但方法返回的"最新库存"是 `stock.getCount().add(count)`（旧读数 + 变更数，代码注释自认"此时不好去查询最新库存"），并发下经 `ErpStockRecordServiceImpl#createStockRecord` 写入台账的结存失真；`stock == null` 分支直接 insert，若 `erp_stock` 无 `(product_id, warehouse_id)` 唯一索引则并发首插重复。

**解决**: `erp_stock` 必须建 `(product_id, warehouse_id)` 唯一索引，insert 冲突时捕获异常重查；台账结存改为 UPDATE 成功后同事务回读 `count`（`SELECT count FROM erp_stock WHERE id = #{id}`），不要用内存计算值。

### 3.2 默认仓库/默认账户切换非原子，并发下出现双默认或无默认

**问题**: 两个管理员同时把不同仓库/结算账户设为默认，最终可能两个都是默认或都不是。

**原因**: `ErpWarehouseServiceImpl#updateWarehouseDefaultStatus` 与 `ErpAccountServiceImpl#updateAccountDefaultStatus` 都是先 `selectByDefaultStatus()` 查出旧默认、逐条关闭、再设置新默认的"读-写"序列；`selectByDefaultStatus` 只返回一行（只关一个旧默认），且 **`ErpAccountServiceImpl#updateAccountDefaultStatus` 连 `@Transactional` 都没有**，两条 UPDATE 各自提交，中途失败留下中间状态。

**解决**: 至少给 account 版补上 `@Transactional(rollbackFor = Exception.class)`；更稳妥用单条 SQL 原子切换：

```java
// UPDATE erp_warehouse SET default_status = (id = #{id}) WHERE deleted = 0
warehouseMapper.updateDefaultStatusAtomically(id);
```

## 4. 数据一致性相关

### 4.1 产品删除校验仍有缺口：漏掉调拨明细/库存余量/库存流水，删后异常分支 NPE

**问题**: 仅出现在库存调拨单（`erp_stock_move_item`）中、或已有 `erp_stock`/`erp_stock_record` 记录的产品仍可被删除，相关记录悬空；后续相关操作在抛业务异常时先抛 `NullPointerException`（500），掩盖真实错误。

**原因**: `ErpProductServiceImpl#deleteProduct` 依次校验采购订单/采购入库/采购退货/销售订单/销售出库/销售退货/其它入库/其它出库/库存盘点**九类**明细引用（对应错误码 1_030_500_002~010），但未校验 `erp_stock_move_item`、`erp_stock`、`erp_stock_record` 三类库存域数据；而 `ErpStockServiceImpl#updateStockCountIncrement` 的库存不足提示 `productService.getProduct(productId).getName()`、`ErpPurchaseOrderServiceImpl#updatePurchaseOrderInCount` 的超量提示同理，产品被逻辑删除后 `selectById` 返回 null 直接 `.getName()` NPE。

**解决**: `deleteProduct` 补齐对调拨明细、`erp_stock`、`erp_stock_record` 的 `selectCount` 校验（参照已有的九类写法，并新增错误码）；错误消息拼接处改为判空或统一走 `validProductList`。

### 4.2 仓库/客户/供应商/结算账户删除无任何引用校验

**问题**: 有库存、有单据的仓库，有销售订单的客户，有采购订单的供应商，有付款单的结算账户，都能直接删除，单据展示与统计悬空。

**原因**: `ErpWarehouseServiceImpl#deleteWarehouse`、`ErpCustomerServiceImpl#deleteCustomer`、`ErpSupplierServiceImpl#deleteSupplier`、`ErpAccountServiceImpl#deleteAccount` 全部只做 `validateXxxExists` 后直接 `deleteById`，无任何引用检查（对比 `deleteProduct` 至少校验了九类单据）。

**解决**: 参照 `ErpProductServiceImpl#deleteProduct` 模式，删除前逐域 `selectCount` 校验引用；仓库至少校验 `erp_stock` 与未完成单据，账户至少校验付款/收款单引用。

### 4.3 BigDecimal 比较必须用 compareTo 而非 equals（v2026.11 已修正 6 处）

**问题**: 单据数量/金额回写处用 `BigDecimal.equals` 比较，`1.0` 与 `1.00`（scale 不同）被判为不等，导致"全部入库/退货/收款完成"的回写判定失效——明细实际已收/已发完毕，订单项累计字段却不会置为完成态。

**原因**: `BigDecimal.equals` 同时比较数值与 scale（`new BigDecimal("1.0").equals(new BigDecimal("1.00"))` 为 false）；乘除计算产出的金额 scale 各不相同。v2026.11 已在 6 处由 `equals` 改为 `compareTo(...) == 0`：采购订单 inCount/returnCount 回写（`ErpPurchaseOrderServiceImpl` 196/216 行）、销售订单 outCount/returnCount 回写（`ErpSaleOrderServiceImpl` 208/228 行）、销售出库收款价回写（`ErpSaleOutServiceImpl` 201 行）、销售退货退款价回写（`ErpSaleReturnServiceImpl` 201 行）。

**解决**: 写代码时金额/数量相等判断一律使用 `compareTo(...) == 0`（或 `compareTo(...) > 0 / < 0`），不要使用 `equals`；新增代码 review 时把 `BigDecimal.equals` 当作明确缺陷处理。

## 5. 状态机与操作日志相关

### 5.1 全模块无操作日志，审核状态机仅两态，变更不可追溯

**问题**: 单据的创建、审核/反审核、删除全无操作日志，库存变动的"谁在什么时候审的"无法追溯；审核状态只有"未审核(10)/已审核(20)"两态。

**原因**: `enums/LogRecordConstants` 是**空接口**（未定义任何常量），全模块 grep 不到一处 `@LogRecord`，10+ 个 ServiceImpl（`ErpPurchaseOrderServiceImpl`、`ErpStockInServiceImpl`、`ErpStockCheckServiceImpl`、`ErpFinancePaymentServiceImpl` 等）顶部均留有 `// TODO 芋艿：记录操作日志`；`ErpAuditStatus` 类上 TODO 注明未来接入工作流补充"待提交/审核不通过"等状态。各单据审核入口统一用 `updateByIdAndStatus(id, oldStatus, ...)` 乐观锁做并发防护（这点是对的），但状态流转之外没有审计。

**解决**: 接入 `yudao-spring-boot-starter-biz-operatelog`，为 `createXxx`/`updateXxxStatus`/`deleteXxx` 补 `@LogRecord` 注解并填充 `LogRecordConstants`；扩展 `ErpAuditStatus` 前同步字典 `erp_audit_status` 与前端状态映射。

## 6. 错误码相关

### 6.1 多组错误码互相冲突/错段，前端按 code 分支会错乱

**问题**: 同一错误码对应多个不同含义，日志排障与前端按 code 的特殊处理（如提示语、跳转）被误导。

**原因**: `enums/ErrorCodeConstants` 中：

- `SUPPLIER_NOT_EXISTS` 与 `SUPPLIER_NOT_ENABLE` 同为 `1_030_100_000`；
- `STOCK_MOVE_*` 六个错误码整段复用 `STOCK_OUT_*` 的 `1_030_402_000~005`；
- `PRODUCT_CATEGORY_EXITS_PRODUCT`（`1_030_502_002`）与 `PRODUCT_UNIT_EXITS_PRODUCT`（`1_030_502_002`）完全相同；
- 客户/销售段注释声明 `1_030-2xx`，实际全部使用 `1_020-2xx`。

**解决**: 按段重新规划并迁移（新码 + 兼容旧码映射）；至少先把三组完全重复的错开；建议在 CI 中加错误码段唯一性校验脚本。

## 7. 接口与命名相关

### 7.1 Swagger @Tag 复制粘贴错误：盘点单接口显示为"库存调拨单"（v2026.11 已修复）

**问题**: Swagger 文档中"库存盘点"全部接口曾显示为"管理后台 - ERP 库存调拨单"，与 `ErpStockMoveController`（真正的调拨单，`/erp/stock-move`）完全同名；结算账户精简列表的方法名叫 `getWarehouseSimpleList`。

**原因**: `ErpStockCheckController` 类级 `@Tag(name = "管理后台 - ERP 库存调拨单")` 是从调拨单复制后未改（实际路径 `/erp/stock-check` 是盘点单）；`ErpAccountController` 的 `/simple-list` 方法名复制自仓库模块。

**修复状态**: v2026.11 已将 `ErpStockCheckController` 的 `@Tag` 与全部 `@Operation` 文案修正为"库存盘点单"，导出文件名同步修正为"库存盘点单.xls"（`ErpStockCheckSaveReqVO` 中"出库xx"提示语也一并改为"盘点xx"，id 不再声明 requiredMode=REQUIRED）；`getWarehouseSimpleList` 方法名仍未改。若旧版前端/Swagger 缓存按 @Tag 名称区分控制器，升级后需清缓存核对。

**解决**: 联调时以 `@RequestMapping` 路径为准，勿按 `@Tag` 名称区分控制器；`ErpAccountController` 的方法名可在后续版本改名 `getAccountSimpleList`。

## 8. 参数校验与异常相关

### 8.1 付款/收款单校验用 hutool Assert，业务错误抛成 IllegalArgumentException（500）

**问题**: 付款单里选择与供应商不匹配的采购入库单时，前端收到 500 系统异常而非"供应商必须相同"的可读提示；传错 bizType 时同理。

**原因**: `ErpFinancePaymentServiceImpl#validateFinancePaymentItems` 使用 `Assert.equals(purchaseIn.getSupplierId(), supplierId, "供应商必须相同")`，hutool `Assert` 抛的是 `IllegalArgumentException` 而非 `ServiceException`；同文件及 `updatePurchasePrice` 中 `throw new IllegalArgumentException("业务类型不正确：" + item.getBizType())` 同样绕过了业务异常体系。

**解决**: 统一改用 `ServiceExceptionUtil.exception(ErrorCode)`，为"供应商不一致""业务类型非法"新增错误码；不要用 hutool Assert 做对外接口的业务校验。

### 8.2 采购入库单 accountId、其它入库/出库单的 supplierId/customerId 可空却强制校验，报"不存在"误导

**问题**: 采购入库单不填结算账户、其它入库单不填供应商、其它出库单不填客户时，保存直接报"结算账户/供应商/客户不存在"，与采购订单、付款单（账户均可空）等行为不一致。

**原因**: `ErpPurchaseInSaveReqVO.accountId`、`ErpStockInSaveReqVO.supplierId`、`ErpStockOutSaveReqVO.customerId` 均无 `@NotNull`（VO 层允许为空），但 `ErpPurchaseInServiceImpl#createPurchaseIn/updatePurchaseIn` 无条件调用 `accountService.validateAccount(...)`，`ErpStockInServiceImpl#createStockIn/updateStockIn` 无条件调用 `supplierService.validateSupplier(...)`，`ErpStockOutServiceImpl#createStockOut/updateStockOut` 无条件调用 `customerService.validateCustomer(...)`；三个 validate 方法对 null 查不到即抛 `ACCOUNT_NOT_EXISTS` / `SUPPLIER_NOT_EXISTS` / `CUSTOMER_NOT_EXISTS`。对比 `ErpPurchaseOrderServiceImpl`、`ErpFinancePaymentServiceImpl` 均有 `if (accountId != null)` 判空。

**解决**: 二选一对齐：VO 加 `@NotNull` 明确必填；或与订单/付款单一致加 null 判断（关联方可空）。

## 9. 统计口径与多数据库 SQL 相关

### 9.1 统计接口仅统计已审核（status = 20）单据，升级后金额会变小

**问题**: 升级后采购/销售统计（`summary` 与 `time-summary`）金额比旧版本小；单据审核后再反审核会从统计中消失；需要"全部单据"口径的看板/对账与接口对不上。

**原因**: `ErpPurchaseStatisticsMapper.xml` 的 `getPurchasePrice` 与 `ErpSaleStatisticsMapper.xml` 的 `getSalePrice` 中，入库（出库）子查询与退货子查询均新增 `AND status = 20`（`ErpAuditStatus.APPROVE`，已审核）。未审核（10）单据不再计入，反审核回到 10 后从统计中剔除；四个统计端点（含逐月趋势）复用同一 SQL，故金额均随审批状态口径变化。

**解决**: 使用统计接口时按"仅已审核"理解口径，前端看板数字跳变属预期；需要包含未审核单据的全量统计时，另写查询，不能只看该接口。

### 9.2 无顶层 FROM 的统计 SQL 依赖 fromDual()，且不能使用 MySQL 专属函数

**问题**: 手工删掉 `${...SqlDialectUtils@fromDual()}` 后 Oracle 报 `ORA-00923`（缺 FROM）；反过来在 MySQL/PostgreSQL/SQLServer 上出现 `FROM DUAL` 会语法错误。新增原生 SQL 若用 `IFNULL`，在非 MySQL 数据库执行失败。

**原因**: 统计 XML 顶层 SELECT 无 FROM，Oracle 要求 `FROM DUAL`；`SqlDialectUtils.fromDual()` 按运行时数据库方言返回 `FROM DUAL`（Oracle）或空串（其它），因此不能硬编码。原 MySQL 专属 `IFNULL` 已改为标准 `COALESCE(SUM(total_price), 0)`。

**解决**: 不要手工删除该占位；新增原生 Mapper SQL 统一使用 `COALESCE` 等标准函数，避免 `IFNULL`、`DATE_FORMAT`、`LIMIT` 等 MySQL 专属写法，必要时改用 `SqlDialectUtils` 提供的方言片段。

## 10. Excel 导入相关（v2026.11 新增）

### 10.1 两类导入语义不同：基础资料写库，单据明细只回填表单

**问题**: 12 组导入端点（`GET /get-import-template` + `POST /import`）表面上形态一致，实际返回语义完全不同，前端与集成方按同一套逻辑处理会出错。

**原因**: ① 基础资料导入（product/product-category/product-unit/supplier/customer/warehouse）走各 Service 的 `importXxxList(list, updateSupport)`，**真实写库**，返回 `createNames` / `updateNames` / `failureNames`；② 单据明细导入（purchase-order/sale-order/stock-in/stock-out/stock-move/stock-check）统一走 `ErpProductItemImportService.importItems(list)`，**不写库**，只返回 `rows`（`ErpProductItemImportRespVO` 列表）供前端回填明细表单，创建仍要走原有的 create/update 接口；接口签名上的 `updateSupport` 参数被接受但明细导入实际未使用。

**解决**: 前端对明细导入返回值取 `rows` 渲染表格、`failureNames` 提示失败行；不要期待明细导入产生数据落库。判断依据见 `ErpProductItemImportServiceImpl` 中的 `taxMode/checkMode/moveMode/singleWarehouse` 类型分支。

### 10.2 产品导入的分类定位规则：编码优先，仅填名称遇同名多条会被拒

**问题**: 产品导入行只填分类名称且系统中存在多条同名分类时，该行导入失败，报"存在多条，请填写产品分类编码"，大批量导入需重跑。

**原因**: `ErpProductServiceImpl#importProductList` 分类定位逻辑为：分类编码与分类名称至少填一个（都为空记入 failureNames）；填了编码按编码唯一定位（`getProductCategoryByCode`），编码不存在直接失败；仅填名称时按名称查列表（`getProductCategoryListByName`），命中 0 条或 >1 条均记入 failureNames。

**解决**: 批量导入产品前先保证分类编码唯一并尽量填写编码列；模板下载接口（`GET /erp/product/get-import-template`）内置的示例注释也提示了该规则。同理，单位按名称匹配（`getProductUnitByName`），单位名称必须与系统已有单位完全一致。

### 10.3 仓库导入的"是否默认"逐行触发默认互斥重置

**问题**: 导入大 Excel 且多行填写"是否默认 = true"时，每行创建/更新成功后都会单独调用 `updateWarehouseDefaultStatus`，前面的默认仓库被后面的行反复重置；且该互斥切换本身存在并发非原子问题（见 3.2）。

**原因**: `defaultStatus` 不在 `ErpWarehouseSaveReqVO` 中，`ErpWarehouseServiceImpl#importWarehouseList` 在每行 `createWarehouse`/`updateWarehouse` 成功后，若 Excel 填了 `defaultStatus` 就单独调用 `updateWarehouseDefaultStatus`（设为默认会重置其它仓库的默认标记）。同一事务内逐行触发 N 次重置。

**解决**: 导入文件的"是否默认"列只给一行填 true；如需精细控制默认仓库，导入后走 `PUT /erp/warehouse/update-default-status` 单独设置。

### 10.4 导入统一事务与失败隔离：单行失败不影响后续行，但空列表直接抛错

**问题**: 整个导入在一个事务里（`@Transactional(rollbackFor = Exception.class)`），但单行业务失败被 `catch (ServiceException)` 吞掉记入 `failureNames` 继续处理，容易误以为"事务里 catch 了就不会回滚其他行"是 bug；反之传入空文件（解析后 0 行）会整体抛 `ERP_IMPORT_LIST_IS_EMPTY(1_030_700_000)`，没有部分成功的概念。

**原因**: 设计意图即"逐行隔离失败、逐行等值查询判存（避免 IN 超 1000）"：业务校验失败（名称重复、分类不存在等）以 `failureNames`（key=名称/条码/行号，value=原因）返回，只有抛出非 ServiceException 的系统异常才会整体回滚。

**解决**: 调用方需同时处理三种结果：`createNames`/`updateNames` 成功清单、`failureNames` 失败明细、以及 1_030_700_000 空列表异常；不要用"是否抛异常"判断导入是否有失败行。

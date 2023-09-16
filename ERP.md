ERP系统表结构梳理

### 财务管理

#### 销售订单涉及到的表

----- 子查询 -----

select jsh_depot_head.id from (
jsh_depot_head：单据主表

jsh_depot_item：单据子表，(记录商品信息、价格信息...主键id)

jsh_material：产品表，规格、数量等信息

jsh_material_extend：产品价格扩展表

jsh_depot_head : jsh_depot_item > 1:n

jsh_depot_item : jsh_material > n:n

jsh_depot_item :  jsh_material_extend > n:n
) b

----- 主查询 -----

jsh_depot_head：单据主表

jsh_supplier：供应商/客户信息表

jsh_user：用户表

jsh_account：账户信息（结算账户）

jsh_depot_head : jsh_supplier > 1:1

jsh_depot_head : jsh_user > 1:1

jsh_depot_head : jsh_account > 1:n

通过单据主表id去单据子表中查询明细（商品销售明细），通过单据子表商品id去产品表查询产品信息，通过单据子表（商品价格表id）去价格表中查询产品对应的价格等信息。最后根据查询过滤条件再分组，获取到当前租户能查询到的数据主键id。

根据主键id和单据主表连表查询获取全部数据，再根据供应商表、用户表、账户表连表查询过滤得到最终数据。
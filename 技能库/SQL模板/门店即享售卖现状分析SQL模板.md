---
created: 2026-12-18
updated: 2026-12-18
tags: [技能库, SQL模板, 门店即享, 覆盖率, PSD, 连带率, 取餐方式]
---

# 门店即享售卖现状分析 · SQL 模板

> **适用**：门店侧商品的「**铺在哪 / 卖得怎样 / 差异在哪一环**」类分析 —— 覆盖率、店均 PSD、连带率、取餐方式拆解、覆盖策略（流量档 × 覆盖率）
> **来源**：2026-12-18 [[杭州进店即享售卖分析-2026年12月]] 实战（45 个 区×场景 组合 + 12 区 + 6 场景 + 5 个流量档）
> **配套方法论**：[[运营数据分析方法论]] 第十节「指标差异的因子拆解」

---

## 零、开工前必查的三件事（**口径三查**）

| # | 查什么 | 怎么查 | 本轮的坑 |
|:-:|:--|:--|:--|
| 1 | **品类层级**：要的东西挂在哪个 `one_category_name` 下 | `select one_category_name, two_category_name, count(distinct cmdty_code) 商品数, sum(cmdty_sale_cnt) 件数 … group by` | **即享咖啡挂在「周边商品」下**（不在「饮品」下）→ 过滤饮品必须写 `one_category_name = '饮品' or two_category_name = '即享咖啡'`，**不能写 `<> '周边商品'`**（会连即享一起排掉）|
| 2 | **枚举码值**：注释写的值是不是真值 | 找可反推的字段（配送费 → order_type）；或看实测分布 | `coop_pattern_name` 注释「直营/代理」**实测「自营/联营」**，照注释写返回 0 行；`order_type` 注释只给中文不给码值 → **实测 1=外卖 / 2=自取** |
| 3 | **分母性质**：全量还是子集 | 两个口径都先算一遍对比 | 全部门店 vs 即享门店 的渗透率差 **4.2 倍**（0.0952% vs 0.3973%）→ **区与区比较必须用「即享门店」口径** |

**另外两条**：`dw_dim.dim_cmdty_shop_feature_d_his` 的分区要先 `select max(dt)` 确认；`shop_feature_name = '即享咖啡售卖'` 只在**杭州 + 广州**有数据。

---

## 一、骨架：即享门店 CTE + 订单级打标（**所有分析的基础**）

```sql
with shop as (
    select dept_id
    from dw_dim.dim_cmdty_shop_feature_d_his
    where dt = '2026-12-03'                    -- ⚠️ 先确认最新分区
      and shop_feature_name = '即享咖啡售卖'
    group by dept_id
),
ord as (   -- ★ 必须先聚合到「订单」粒度，再算任何订单级指标
    select o.dept_id
         , o.area_name
         , o.shop_type
         , o.order_id
         , max(o.order_type)                                                    as order_type
         , max(case when o.one_category_name = '饮品' then 1 else 0 end)         as has_drink
         , max(case when o.one_category_name = '食品' then 1 else 0 end)         as has_food
         , max(case when o.two_category_name = '即享咖啡' then 1 else 0 end)     as has_inst
         , sum(case when o.one_category_name = '饮品' then o.cmdty_sale_cnt else 0 end)   as drink_cnt
         , sum(case when o.two_category_name = '即享咖啡' then o.cmdty_sale_cnt else 0 end) as inst_cnt
    from dw_dwm.dwm_mg_order_cmdty_market_wide_d_view o
    where o.dt between '2026-12-03' and '2026-12-17'
      and o.order_status = 50
      and o.order_cmdty_situation <> 2
      and o.city_name = '杭州'
      and o.coop_pattern_name = '自营'           -- ⚠️ 不是「直营」
      and o.dept_id in (select dept_id from shop)
    group by o.dept_id, o.area_name, o.shop_type, o.order_id
)
```

**三条硬规则：**

1. **订单级 `max(case when …)`**：一单多行商品，`max` 在 0/1 上 = 逻辑 OR。**必须 `else 0`**（`else null` 会把没满足的行变 null，聚合出错）
2. **每个 `select` / 子查询都要带 `where`**（平台会报「当前查询语句中或者子查询中缺失where语句」）；外层无过滤写 `where 1 = 1`
3. **Doris 不认 `group by 1`**（Spark/Hive 认）→ 用表达式或别名；另：Hive 与 Doris 的表**不能 join**

---

## 二、指标定义（三个分母，别混）

| 指标 | 公式 | 说明 |
|:--|:--|:--|
| **即享 PSD** | 即享件数 ÷ 即享门店数 ÷ 天数 | 「店均」的分母永远是**即享门店数**，不是全部门店 |
| **连带率** | 含即享订单 ÷ 含饮品订单 | **订单口径**（推荐，跟业务语言一致）|
| 件数渗透率 | 即享件数 ÷ (饮品件数 + 即享件数) | 分母**剔掉食品和周边其他** |
| 每单即享件数 | 即享件数 ÷ 含即享订单 | 判断「买了带几件」 |

---

## 三、三因子分解（回答「差异在哪一环」）

```sql
-- 接第一节 ord
select `area_name`                                                     as `行政区`
     , count(distinct `dept_id`)                                        as `门店数`
     , round(count(distinct case when `has_drink` = 1 then `order_id` end)
             / nullif(count(distinct `dept_id`), 0) / 15, 1)             as `①单店饮品单`
     , round(sum(case when `has_drink` = 1 and `has_inst` = 1 then 1 else 0 end) * 100.0
             / nullif(sum(case when `has_drink` = 1 then 1 else 0 end), 0), 2)
                                                                        as `②订单渗透率_pct`
     , round(sum(`inst_cnt`) * 1.0
             / nullif(sum(case when `has_inst` = 1 then 1 else 0 end), 0), 2)
                                                                        as `③每单即享件数`
     , round(sum(`inst_cnt`) / nullif(count(distinct `dept_id`), 0) / 15, 2)
                                                                        as `即享PSD`
from ord
group by `area_name`
order by `即享PSD` desc
```

**自检**：`① × ②÷100 × ③ ≈ 即享PSD`（不必严格相等 —— 一部分即享订单不含饮品）
**判读**：**哪个因子的极差最大，差异就在哪一环**。本轮实测 —— 客流 1.57 倍 / 订单渗透 5.12 倍 / 每单件数 1.46 倍 → 差异在渗透率。

---

## 四、区 × 场景 交叉（一次出全部组合）

```sql
-- 接第一节 ord，外层再套一层把 dept_id 压到门店级
, st as (
    select `dept_id`
         , max(`area_name`) as `area_name`
         , max(`shop_type`) as `shop_type`
         , count(distinct `order_id`) as `ord_cnt`
         , sum(`drink_cnt`) as `drink_cnt`
         , sum(`inst_cnt`) as `inst_cnt`
         , sum(case when `has_drink` = 1 then 1 else 0 end) as `drink_ord`
         , sum(case when `has_inst` = 1 then 1 else 0 end) as `inst_ord`
         , sum(case when `has_drink` = 1 and `has_inst` = 1 then 1 else 0 end) as `both_ord`
    from ord group by `dept_id`
)
select case `shop_type`
            when 1 then '写字楼' when 2 then '商场' when 3 then '医院'
            when 4 then '学校'   when 5 then '临街商铺' when 6 then '交通枢纽'
            when 7 then '生活社区' when 12 then '技术专用实验店'
            when 99 then '其他'
            else concat('未知:', cast(`shop_type` as string)) end       as `门店场景`
     , `area_name`                                                      as `行政区`
     , count(distinct `dept_id`)                                        as `即享门店数`
     , round(sum(`drink_cnt`) / count(distinct `dept_id`) / 15, 0)       as `饮品PSD`
     , round(sum(`inst_cnt`) / count(distinct `dept_id`) / 15, 2)        as `即享PSD`
     , round(sum(`both_ord`) * 100.0 / nullif(sum(`drink_ord`), 0), 2)    as `即享连带率_pct`
     , round(sum(`inst_cnt`) * 1.0 / nullif(sum(`inst_ord`), 0), 2)       as `每单即享件数`
from st
group by `area_name`, `shop_type`
order by `即享PSD` desc
```

**⚠️ 门店数 <5 的组合只报方向、不报倍数**（本轮 45 个组合里有 26 个是 1~4 家店）。

---

## 五、外卖 / 自取 拆解（**下任何结论前先拆这一层**）

```sql
-- 接第一节 ord（含 order_type）
select case when `order_type` = 1 then '1 外卖' else '2 自取' end        as `取餐方式`
     , count(distinct `order_id`)                                       as `订单数`
     , round(count(distinct `order_id`) * 100.0
             / sum(count(distinct `order_id`)) over (), 1)               as `订单占比_pct`
     , round(sum(`inst_cnt`) / 15.0, 2)                                  as `即享件数_日均`
     , sum(case when `has_inst` = 1 then 1 else 0 end)                    as `含即享订单`
     , round(sum(case when `has_inst` = 1 then 1 else 0 end) * 100.0
             / nullif(sum(case when `has_drink` = 1 then 1 else 0 end), 0), 2)
                                                                        as `连带率_pct`
     , round(sum(`inst_cnt`) * 1.0
             / nullif(sum(case when `has_inst` = 1 then 1 else 0 end), 0), 2)
                                                                        as `每单即享件数`
from ord
group by case when `order_type` = 1 then '1 外卖' else '2 自取' end
```

**为什么必须拆**：本轮实测 —— **外卖只占 23.8% 的订单，却贡献 52.1% 的即享件数；连带率 0.69% vs 0.19%（3.63 倍）**。混着看会被渠道结构污染。
**顺手做混成检验**：`整体 = w×外卖 + (1−w)×自取`，反解 w 看现不现实（见 [[运营数据分析方法论]] 10.4）。

---

## 六、流量档 × 覆盖率（**覆盖策略：高流量店有没有铺**）

```sql
with shop as (
    select dept_id from dw_dim.dim_cmdty_shop_feature_d_his
    where dt = '2026-12-03' and shop_feature_name = '即享咖啡售卖' group by dept_id
),
st as (   -- ★ 注意：这里不限定即享门店，要用「全部门店」才能算覆盖率
    select o.dept_id
         , max(o.area_name) as area_name
         , sum(case when o.one_category_name = '饮品' then o.cmdty_sale_cnt else 0 end) / 15.0 as drink_psd
    from dw_dwm.dwm_mg_order_cmdty_market_wide_d_view o
    where o.dt between '2026-12-03' and '2026-12-17'
      and o.order_status = 50 and o.order_cmdty_situation <> 2
      and o.city_name = '杭州' and o.coop_pattern_name = '自营'
    group by o.dept_id
),
tagged as (
    select s.dept_id, s.drink_psd
         , case when s.area_name in ('上城区','拱墅区','西湖区','滨江区') then 'A 核心区'
                when s.area_name in ('萧山区','余杭区','钱塘区','临平区') then 'B 近郊'
                when s.area_name in ('建德市','临安区','桐庐县','富阳区') then 'C 郊县'
                else 'D 其他' end as area_type
         , case when s.drink_psd < 300 then '1 <300'
                when s.drink_psd < 400 then '2 300~400'
                when s.drink_psd < 500 then '3 400~500'
                when s.drink_psd < 600 then '4 500~600'
                else '5 ≥600' end as traffic_band
         , case when sh.dept_id is not null then 1 else 0 end as is_inst
    from st s left join shop sh on s.dept_id = sh.dept_id
)
select `area_type` as `区域类型`, `traffic_band` as `流量档`
     , count(distinct `dept_id`) as `门店数`
     , sum(`is_inst`) as `即享门店数`
     , round(sum(`is_inst`) * 100.0 / nullif(count(distinct `dept_id`), 0), 1) as `即享覆盖率_pct`
     , round(avg(case when `is_inst` = 1 then `drink_psd` end), 0) as `即享店平均流量`
     , round(avg(case when `is_inst` = 0 then `drink_psd` end), 0) as `未上店平均流量`
from tagged
group by `area_type`, `traffic_band`
order by `area_type`, `traffic_band`
```

**两列「平均流量」是自检**：同档内 即享店 和 未上店 流量是否接近 → 接近说明**铺店是按档均匀挑的**；差很多说明当年轻流量挑过。

---

## 七、品类结构探查（确认口径，跑分析前先过一遍）

```sql
select o.one_category_name                                       as `一级分类`
     , o.two_category_name                                       as `二级分类`
     , count(distinct o.cmdty_code)                               as `商品数`
     , sum(o.cmdty_sale_cnt)                                       as `件数`
     , round(sum(o.new_user_pay_money), 2)                        as `实付金额`
from dw_dwm.dwm_mg_order_cmdty_market_wide_d_view o
where o.dt between '2026-12-03' and '2026-12-17'
  and o.order_status = 50 and o.order_cmdty_situation <> 2
  and o.city_name = '杭州' and o.coop_pattern_name = '自营'
group by o.one_category_name, o.two_category_name
order by `件数` desc
```

**不加 `shop` 限定 = 全部门店口径；加上 = 即享门店口径**（同一个 SQL 换个范围，数字差 4~5 倍很正常）。
**本轮实测结构**：饮品 87.6% / **食品 9.95%** / 周边商品 2.45%（即享 1.83 属周边）→ **食品会稀释渗透率分母 13.8%**。

---

## 八、本轮实测关键数字（杭州 · 15 天 · 供下次对照）

| 指标 | 值 |
|:--|:--|
| 覆盖率 | 215 / 1,125 = **19.1%** |
| 即享 PSD | **1.83**（目标 15）|
| 差异来源 | 连带率 **86%** / 客流 9% / 每单件数 5% |
| 连带率 极差 | 建德 **0.62%** … 滨江 0.25%（2.48 倍）|
| 场景 连带率 | 生活社区 **0.41%** > 商场 0.30% > 写字楼 0.28% > 学校 0.18% |
| 外卖 vs 自取 | 0.69% vs 0.19%（**3.63 倍**）；外卖 23.8% 订单 → **52.1%** 即享件数 |
| 自取连带率 | **全城 0.20%**（45 个组合 0.11%~0.30%）→ 最大机会池 |
| 核心区高流量店 | ≥500 件/天 85 家中只铺 21 家（24.7%）· 郊县 48.6% |

---

关联：[[杭州进店即享售卖分析-2026年12月]] · [[门店即享复购分析SQL模板]] · [[运营数据分析方法论]] · [[SQL经验库]] · [[dwm_mg_order_cmdty_market_wide_d_view]] · [[渠道层级总览]]

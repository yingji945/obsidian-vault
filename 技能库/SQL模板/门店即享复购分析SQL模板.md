---
created: 2026-11-18
updated: 2026-12-23
tags: [技能库, SQL模板, 门店即享, 复购分析, 漏斗, 渠道, 交叉分析]
---

# 门店即享复购分析 · SQL 模板

> **适用**：门店侧商品的「首次购买 → 后续复购」分析（门店复购 / 线上自营复购 / 公域复购），以及门店即享商品的曝光-点击-下单漏斗
> **来源**：2026-11-18 SP4386 咖啡液渠道价值评估实战（跑了 12 组 SQL，踩了 8 个坑）

---

## 零、开工前必查的四件事

| # | 查什么 | 怎么查 | 影响 |
|:-:|:--|:--|:--|
| 1 | **表在哪个引擎** | Hive / Doris 各跑一次 `select 1 from 表 limit 0` | 跨引擎不能 join；`ads_inst_*` 在 **Doris**，`dwm_*` / `dws_*` 在 **Hive** |
| 2 | **商品/套餐的识别字段** | 探针：`select cmdty_code, cmdty_name, package_code, package_id ... group by` | 套餐用 **`package_code`**（`PF%` / `CHPF%`），**不是 `package_id`**（后者全空）|
| 3 | **各品上线日** | 问人，或 `min(dt)` | 上线日不同 → 观察窗口不同 → **不能直接比复购周期**（左截断）|
| 4 | **有效订单口径** | 见第一节 | 少了会多算 1~2% 退款/损耗单 |

---

## 一、标准口径（门店侧）

```sql
-- 有效订单：已支付 ≠ 有效
and order_pay_time is not null
and order_status = 50
and order_cmdty_situation <> 2      -- 排除损耗
and city_name in ('广州', '杭州')
and mem_id is not null
```

**即享商品编码池（7 个）**：

```sql
SP4339  生椰拿铁咖啡饮料 300mL
SP4384  柚C美式咖啡饮料 300mL
SP4386  浓缩咖啡液·意式黑咖 2 颗      ← 主力品
SP4387  浓缩咖啡液·意式黑咖 8 颗
SP4388  冻干咖啡·深烘黑咖啡 18 袋
SP4379  意式拼配咖啡豆 500g
SP4469  浓缩咖啡液·生椰风味 2 颗      ← 2026-11-05 才上线
```

**即享售卖门店**：

```sql
select dept_id
from dw_dim.dim_cmdty_shop_feature_d_his
where dt = date_sub(current_date(), 1)
  and shop_feature_name = '即享咖啡售卖'
group by dept_id
```

> ⚠️ 这是「**今天**在卖即享的门店」快照。若期间有关店/停售，历史订单会被过滤掉。当前门店稳定，影响可忽略；如果项目期长或门店有变动，需改成按历史分区取。

---

## 二、骨架：门店首次购买 → 某渠道复购

### 2.1 结构总览

```
params          时间参数，集中一处
inst_shops      即享售卖门店
shop_buyers     ← 核心：首次购买目标商品的人 + T0
                  （选人池，下游全部引用它）
[可选] new_users  只保留电商自营新客（anti-join T0 前购买）
re_buy          T0 之后的复购行为
base            shop_buyers LEFT JOIN re_buy（保住未复购的人）
final           汇总指标
```

### 2.2 可复制骨架

```sql
with params as (
    select '2026-10-12' as start_d
         , '2026-11-18' as end_d
         , '2026-11-18' as obs_end
),
inst_shops as (
    select dept_id
    from dw_dim.dim_cmdty_shop_feature_d_his
    where dt = date_sub(current_date(), 1)
      and shop_feature_name = '即享咖啡售卖'
    group by dept_id
),

-- ① 首次购买 + T0（唯一选人入口）
shop_buyers as (
    select t.mem_id
         , min(date(t.order_pay_time)) as t0
    from dw_dwm.dwm_mg_order_cmdty_market_wide_d_view t
    join inst_shops s on t.dept_id = s.dept_id
    cross join params p
    where t.dt >= p.start_d
      and t.dt <= p.end_d
      and date(t.order_pay_time) >= p.start_d
      and date(t.order_pay_time) <= p.end_d
      and t.order_pay_time is not null
      and t.order_status = 50
      and t.order_cmdty_situation <> 2
      and t.city_name in ('广州', '杭州')
      and t.mem_id is not null
      and t.cmdty_code = 'SP4386'
    group by t.mem_id
),

-- ② 复购（门店 / 线上自营 / 公域 各自换这一段）
re_buy as (
    select b.mem_id
         , min(datediff(date(t.order_pay_time), b.t0))       as 首复购天数
         , count(distinct date(t.order_pay_time))            as 复购天数
         , count(distinct t.order_id)                        as 复购单数
         , count(distinct t.cmdty_code)                      as 复购品数
         , round(sum(t.cmdty_pay_amt), 2)                    as 复购金额
    from shop_buyers b
    join dw_dwm.dwm_mg_order_cmdty_market_wide_d_view t
      on t.mem_id = b.mem_id
    join inst_shops s on t.dept_id = s.dept_id
    cross join params p
    where t.dt >= p.start_d
      and t.dt <= p.obs_end
      and t.order_pay_time is not null
      and t.order_status = 50
      and t.order_cmdty_situation <> 2
      and t.city_name in ('广州', '杭州')
      and t.cmdty_code in ('SP4339','SP4384','SP4386','SP4387','SP4388','SP4379','SP4469')
      -- 🔴 关键：T0 之后，且排除 T0 当天买同一商品（那是首次购买本身）
      and datediff(date(t.order_pay_time), b.t0) > 0
    group by b.mem_id
),

base as (
    select b.mem_id, b.t0
         , r.首复购天数, r.复购天数, r.复购单数, r.复购品数, r.复购金额
    from shop_buyers b
    left join re_buy r on b.mem_id = r.mem_id      -- LEFT：保住未复购的人做分母
    where 1 = 1
)

select count(distinct mem_id)                                                  as 总人数
     , count(distinct if(复购单数 > 0, mem_id, null))                           as 复购人数
     , round(count(distinct if(复购单数 > 0, mem_id, null)) * 100.0
             / count(distinct mem_id), 2)                                       as 复购率
     , round(sum(复购金额), 2)                                                  as 复购金额
     , round(sum(复购金额) / nullif(count(distinct if(复购单数 > 0, mem_id, null)), 0), 2) as 复购客单价
     , round(avg(if(复购单数 > 0, 首复购天数, null)), 1)                         as 平均首复购天数
     , round(avg(if(复购单数 > 0, 复购品数, null)), 1)                           as 平均复购品数
from base
where 1 = 1
```

---

## 三、五条硬规则（每条都踩过坑）

### 规则 1：T0 当天那一单必须排除

**症状**：含当天复购率算出 **100%**，复购人数 = 总人数。

**原因**：T0 就是「买目标商品那天」，如果复购条件用 `>= t0`，那笔首次购买就被当成复购算回去了——自我循环。

**正确写法**：

```sql
-- 严格口径
and datediff(date(t.order_pay_time), b.t0) > 0

-- 宽松口径（含 T0 当天，但排除目标商品本身）
and not (t.cmdty_code = 'SP4386' and datediff(date(t.order_pay_time), b.t0) = 0)
```

`re_buy` 里必须**先筛掉不合格的行**再统计，否则 `count(o.mem_id)` 会把整个池子算成复购。

---

### 规则 2：不同 T0 的人必须给同样长的窗口

**症状**：按时间切段比复购率，得出「早期用户更会复购」这类结论，但换个切法结论就反了。

**原因**：`t0` 晚的人观察期天然短，复购率必然被压低。按时间段分组等于把「人群质量」和「观察期长度」混在一起。

**正确写法**：统一切到某个固定窗口，并把人限制在「能拥有完整窗口」的范围内：

```sql
-- 想要 T0 + 7 天窗口 → 只留 t0 <= obs_end - 7 的人
and t.dt <= '2026-11-11'
...
and datediff(date(t.order_pay_time), b.t0) <= 7
```

**实战数据**：SP4386 五周 7 天复购率 17.77% / 15.76% / 12.17% / 18.07% / 12.54%，**无趋势**，围绕 15% 波动。用时间切段法会得出完全错误的「早期更好」结论。

---

### 规则 3：比较不同商品前，先查上线日（左截断）

**症状**：SP4469 生椰的「平均首复购 13.8 天」，主力品 SP4386 只有 6.1 天，差点得出「生椰是零食、意式是口粮」的结论。

**原因**：SP4469 **11-05 才上线**，观察期只有 13 天。任何人的生椰复购天数都不可能小于 `11-05 − t0`，这个 13.8 天是被窗口强行拉长的，不是真实周期。

**正确做法**：把所有品统一切到**最晚上线那个品的窗口长度**：

```sql
-- 最晚上线日 11-05，观察截止 11-18 → 13 天
and date(t.order_pay_time) >= '2026-11-05'
```

**实战结果**：统一切到 13 天后，SP4386 13.76%、SP4469 6.19% —— 生椰不但不慢，还是第二受欢迎。

---

### 规则 4：漏斗要严格，每级都带累积条件

**症状**：下单人数 > 商品点击人数，漏斗倒挂。

**原因**：各级都用 `count(distinct if(flag = 1, mem_id, null))`，统计的是「当天有该行为的**所有人**」，各级之间没有约束。有人没点击过，但从历史订单/收藏直达商详下单，就被算进「下单人数」。

**正确写法**（累积条件）：

```sql
, count(distinct if(bw = 1, mem_id, null))                                     as L1_曝光
, count(distinct if(bw = 1 and ck = 1, mem_id, null))                          as L2_点击
, count(distinct if(bw = 1 and ck = 1 and card_ck = 1, mem_id, null))          as L3_卡片点击
, count(distinct if(bw = 1 and ck = 1 and card_ck = 1 and detail_bw = 1
                    , mem_id, null))                                           as L4_商详
, count(distinct if(bw = 1 and ck = 1 and card_ck = 1 and detail_bw = 1
                    and pay_mem = 1, mem_id, null))                            as L5_支付
```

**两个必说的副作用**：

- 严格漏斗按天算时人数会很小，因为要求全链路**同一天**完成（今天曝光、明天点、后天买就断链）。必须同时给「周期严格漏斗」版本，并说清报数用的是哪个
- 金额也只能算「走完全链路的人」的金额：`sum(if(<全部条件>, pay_amt, 0))`

---

### 规则 5：口径不一致的数字，不许运算

**症状**：用「人均售价」当成本；用不同长度窗口比复购周期；用不同人群的复购人数做减法。

**原因**：数字看着都对，但它们是两把不同的尺子量出来的。

**自检清单**（做任何加减乘除前过一遍）：

| 问自己 | 反例 |
|:--|:--|
| 两个数的**分母人群**一致吗？ | 938 人（7,057 分母）− 389 人（2,827 分母）→ 无意义 |
| 两个数的**观察窗口**一致吗？ | 6.1 天（37 天窗口）vs 13.8 天（13 天窗口）→ 不可比 |
| 这个数是**收入**还是**成本**？ | 把人消费付 7.82 元当采购成本 → 错 |
| 这个数是**人次**还是**人数**？ | 34.7% 人次占比 ≠ 人数占比 |
| 这个数是**应付**还是**实付**？ | `cmdty_pay_amt`（应付）vs `new_user_pay_money`（实付），差 0.44~3.23 元 |

---

## 四、即享行为宽表的漏斗写法（`ads_inst_mem_*_behavior_d_1d_uniq`）

两张表，**都在 Doris**：

| 表 | 维度 | 字段数 | 关键字段 |
|:--|:--|--:|:--|
| `ads_inst_mem_**dept**_behavior_d_1d_uniq` | 日 × 人 × 门店 | 26 | `dept_id` / `city_name` / `first_channel_name` / `third_channel_name` / `is_inst_sale_shop` |
| `ads_inst_mem_**cmdty**_behavior_d_1d_uniq` | 日 × 人 × 商品 | 19 | `cmdty_code` / `cmdty_name`，**无渠道/城市/门店字段** |

### 4.1 为什么要 left join 两表

只有私域资源位产生曝光点击数据。**给曝光侧加渠道过滤会把它清空。**

- `cmdty` 版取商品级四级行为（曝光/点击/卡片点击/商详曝光），**不加渠道过滤**
- `dept` 版筛出「私域 + app/微信小程序」人群池，用 `left join` 限定**下单**侧
- 关联键：`dt + mem_id`

```sql
from beh b
left join user_pool u
       on b.dt = u.dt
      and b.mem_id = u.mem_id
where 1 = 1
-- 曝光/点击：全量（b 侧，不加 u 的条件）
-- 下单/金额：加 u.mem_id is not null
```

### 4.2 三个坑

| 坑 | 说明 |
|:--|:--|
| `is_inst_ord_mem` 语义随表变 | `dept` 版是**人级**「此人当日有即享订单」；`cmdty` 版是**商品行级**「此人当日下了这个商品」。同名不同义 |
| 金额字段要分清 | `inst_cmdty_income_pay_amt` = 即享品类金额（干净）；`inst_ord_cmdty_income_pay_amt` = `dept` 版是整单金额、`cmdty` 版是**按行分摊** |
| Doris 语法 | `group by` 用别名不用序号；`count(distinct if(...))` 报错时改 `count(distinct case when ... then x end)` |

---

## 五、对照组：判断「有效 / 无效 / 增量」的唯一方法

**任何复购率、转化率、导流率，单看数值都无法判断好坏。必须先问一句：对照组是谁？**

### 5.1 标准对照设计

| 要素 | 实验组 A | 对照组 B | 必须一致 |
|:--|:--|:--|:--|
| 人群来源 | 门店买目标商品 | 同门店消费但**没买目标商品** | 同期间、同城市、同门店 |
| 起点 T0 | 首次买目标商品日 | **首次门店消费日** | 起点性质对齐 |
| 历史状态 | 自营新客（T0 前无单）| 自营新客 | 同「新客 / 沉默」状态 |
| 观察窗口 | T0 + N 天 | T0 + N 天 | **窗口长度必须相同** |
| 人群截断 | `t0 <= obs_end - N` | 同 | 保证人人有完整窗口 |

**唯一允许不同的是「有没有做那个行为」。**

### 5.2 实测效果：三个结论全部翻转

| 渠道 | 实验组 | 对照组 | 倍数 | 无对照时的误判 |
|:--|--:|--:|--:|:--|
| 自营购买率 | 0.20% | 0.03% | **6.7×** | 曾判「渠道断了」，实为**有效但极弱** |
| 公域购买率 | 3.20% | 3.26% | **1.0×** | 曾判「价值最高的路径」，实为**无额外提升** |
| 沉默唤醒率 | 1.37% | 0.54% | **2.54×**（p≈0.01）| 曾判「老客固有行为」，实为**真增量** |

### 5.3 分母必须与对照组同性质

| 场景 | 自营 | 公域 |
|:--|:--|:--|
| 全量用户是否都有账号 | ✅ 有订单即有记录 | 🔴 仅 **16.5%** 有绑定 |
| 全量分母 | 0.31%（37 天）| 0.53% |
| **可观测分母** | 同上 | **3.20%（1,158 人）** |
| 渠道对比用哪个 | **可观测分母** | **可观测分母** |

**规则**：一边人人有记录、一边只有部分有记录时，必须把两边都缩到「可观测人群」再比，否则不可观测的人被当成「没发生」。

### 5.4 小样本必须给区间，不给倍数

| 组别 | n | 比例 | 处理 |
|:--|--:|--:|:--|
| 自营 A 组 | 8 | 0.20% | 报 `95%CI 0.087%~0.394%`，写「显著高于基准」 |
| 公域新会员 | 20 / 48 | 41.67% | 报 `95%CI 27.7%~55.6%` |
| 沉默唤醒 | 7 / 511 | 1.37% | 做两比例 z 检验，报 p 值 |

**n < 30 时，倍数不进汇报正文，只写方向。**

### 5.5 三个账本不能混

| 账本 | 问题 | 指标 |
|:--|:--|:--|
| **渠道账** | 水往哪流？| 各渠道购买率 vs 对照 |
| **品牌账** | 池子有没有变大？| 新客占比 + 沉默唤醒占比 vs 渠道搬运占比 |
| **留存账** | 走了没有？| 唤醒后 N 天内回线上复购率 |

实测：渠道账（自营 6.7×）+ 品牌账（98.11% 真增量）+ 留存账（1.37% 留存失败）= 「入口不是容器」的完整结论。**只用其中一本账，会得出片面甚至相反的结论。**

### 5.6 常见的选择偏差

| 偏差 | 表现 | 破解 |
|:--|:--|:--|
| 有账号 = 老用户 | 把公域 3.20% 当基准行为 | 按**入会时间 vs T0** 拆开 |
| 老客 = 活跃 | 把 898 个沉默用户当活跃老客 | 按**距上次购买天数**分档（90/365）|
| 绑定池重复匹配 | 金额放大近一倍 | 按 `mem_id` 聚合后再关联订单 |
| 平台串号 | 跨平台匹配错人 | `hmp.platform = tpo.platform` 两边都限 |

---

## 六、输出模板：一句结论 + 三条路径对比

```markdown
| 路径 | 复购率 | 观察口径 | 相对效率 |
|:--|--:|:--|:--|
| <基准渠道> | x.xx% | N 天 | 基准 1× |
| 门店 → 门店 | x.xx% | 统一 7 天 | ?× |
| 门店 → 线上自营 | x.xx% | N 天 | 1/?× |
| 门店 → 公域 | x.xx% | N 天 | 1/?× |
```

**必须同时给出的三个数**：

1. **复购率**（用统一窗口的那个口径）
2. **复购客单价**（否则「复购率高」可能是小额补货）
3. **平均首复购天数**（决定触达时点）

只有复购率没有客单价，会得出「16.27% 复购率不错」的误判——实际客单价只有 11.72 元。

---

## 七、即享买家 × 门店饮品交叉（当天同买 · 公域 / 私域 / 总体）

> **场景**：「买饮品送咖啡液」套组选品 / 即享买家的饮品口味画像。2026-12-23 实战（结论见 [[杭州进店即享售卖分析-2026年12月]] 附 D）。
> **口径要点**：窗口 21 天（`2026-12-01~12-21`）、咖啡液 `cmdty_code in ('SP4386','SP4469')`、饮品 `one_category_name = '饮品'`、**同一天同一个人**既有咖啡液又有饮品；分组按**人**、渠道用 `first_channel_name`，**「总体」是公域∪私域的并集（不是交集）**。

### 7.1 三条必须守的规则

| # | 规则 | 为什么 |
|:-:|:--|:--|
| 1 | 订单级先 `group by dt, order_id` + `max(first_channel_name)` 钉唯一渠道 | 一单可带多个渠道值（私域尤甚），不钉会把订单算多次 → [[渠道层级总览]] §三 |
| 2 | 「当天同买」= **同 `mem_id` + 同 `dt`**，不是同 `order_id` | 同一天可能下两张单（外卖一张、自提一张）；用 `mem_id+dt` 聚合再筛才有意义 |
| 3 | 「总体」要 `UNION ALL` 展开成「并集」行 | 三组分法是「公域 / 私域 / 总体」，不是「公域 / 私域 / 都有」——交集那 10 人（0.34%）既属于公域也属于私域，也属于总体 |

### 7.2 SQL 1 · 三组规模（人数 / 件数 / 人均）

```sql
with ord as (
    select o.`dt`, o.`order_id`
         , max(o.`mem_id`)                                                       as `mem_id`
         , max(o.`first_channel_name`)                                           as `l1`
         , max(case when o.`cmdty_code` in ('SP4386','SP4469') then 1 else 0 end) as `has_inst`
         , max(case when o.`one_category_name` = '饮品'        then 1 else 0 end) as `has_drink`
         , sum(case when o.`cmdty_code` in ('SP4386','SP4469') then o.`cmdty_sale_cnt` else 0 end) as `inst_cnt`
         , sum(case when o.`one_category_name` = '饮品'        then o.`cmdty_sale_cnt` else 0 end) as `drink_cnt`
    from dw_dwm.dwm_mg_order_cmdty_market_wide_d_view o
    where o.`dt` between '2026-12-01' and '2026-12-21'
      and o.`order_status` = 50
      and o.`order_cmdty_situation` <> 2
      and o.`city_name` = '杭州'
      and o.`coop_pattern_name` = '自营'
    group by o.`dt`, o.`order_id`
),
mem_day0 as (
    select `mem_id`, `dt`, max(`has_inst`) as `hi`, max(`has_drink`) as `hd`
    from ord
    where 1 = 1 and `mem_id` is not null and `mem_id` <> 0
    group by `mem_id`, `dt`
),
mem_day as (                       -- 谁在哪一天「当天既买咖啡液又买饮品」
    select `mem_id`, `dt` from mem_day0 where 1 = 1 and `hi` = 1 and `hd` = 1
),
mem_tag as (                       -- 按「咖啡液订单」的渠道给每个人打标
    select `mem_id`
         , max(case when `l1` = '公域' then 1 else 0 end) as `买过公域`
         , max(case when `l1` = '私域' then 1 else 0 end) as `买过私域`
    from ord
    where 1 = 1 and `has_inst` = 1
      and `mem_id` is not null and `mem_id` <> 0
      and `mem_id` in (select `mem_id` from mem_day)
    group by `mem_id`
),
grp as (                           -- 按人展开：公域 / 私域 / 总体（并集）
    select `mem_id`, '1 公域' as `组别` from mem_tag where 1 = 1 and `买过公域` = 1
    union all
    select `mem_id`, '2 私域' as `组别` from mem_tag where 1 = 1 and `买过私域` = 1
    union all
    select `mem_id`, '3 总体' as `组别` from mem_tag where 1 = 1
),
day_agg as (
    select `mem_id`, `dt`, sum(`inst_cnt`) as `inst_cnt`, sum(`drink_cnt`) as `drink_cnt`
    from ord where 1 = 1 group by `mem_id`, `dt`
)
select g.`组别`
     , count(distinct g.`mem_id`) as `会员数`
     , sum(c.`inst_cnt`)          as `咖啡液件数`
     , sum(c.`drink_cnt`)         as `饮品件数`
     , round(sum(c.`inst_cnt`)  * 1.0 / nullif(count(distinct g.`mem_id`), 0), 2) as `人均咖啡液件`
     , round(sum(c.`drink_cnt`) * 1.0 / nullif(count(distinct g.`mem_id`), 0), 2) as `人均饮品件`
from grp g
join mem_day m on g.`mem_id` = m.`mem_id`
join day_agg c on m.`mem_id` = c.`mem_id` and m.`dt` = c.`dt`
where 1 = 1
group by g.`组别`
order by g.`组别`
```

**自检**：`3 总体` 会员数 = `1 公域` + `2 私域` − 交集；件数同理。实测 1,004 + 1,936 − 2,930 = 10 人（交集）。

### 7.3 SQL 2 · 当天同买的饮品结构（三组 · 商品级）

```sql
with ord as (
    select o.`dt`, o.`order_id`
         , max(o.`mem_id`) as `mem_id`, max(o.`first_channel_name`) as `l1`
         , max(case when o.`cmdty_code` in ('SP4386','SP4469') then 1 else 0 end) as `has_inst`
         , max(case when o.`one_category_name` = '饮品'        then 1 else 0 end) as `has_drink`
    from dw_dwm.dwm_mg_order_cmdty_market_wide_d_view o
    where o.`dt` between '2026-12-01' and '2026-12-21'
      and o.`order_status` = 50 and o.`order_cmdty_situation` <> 2
      and o.`city_name` = '杭州' and o.`coop_pattern_name` = '自营'
    group by o.`dt`, o.`order_id`
),
mem_day0 as (
    select `mem_id`, `dt`, max(`has_inst`) as `hi`, max(`has_drink`) as `hd`
    from ord where 1 = 1 and `mem_id` is not null and `mem_id` <> 0
    group by `mem_id`, `dt`
),
mem_day as (select `mem_id`, `dt` from mem_day0 where 1 = 1 and `hi` = 1 and `hd` = 1),
mem_tag as (
    select `mem_id`
         , max(case when `l1` = '公域' then 1 else 0 end) as `买过公域`
         , max(case when `l1` = '私域' then 1 else 0 end) as `买过私域`
    from ord
    where 1 = 1 and `has_inst` = 1
      and `mem_id` is not null and `mem_id` <> 0
      and `mem_id` in (select `mem_id` from mem_day)
    group by `mem_id`
),
grp as (
    select `mem_id`, '1 公域' as `组别` from mem_tag where 1 = 1 and `买过公域` = 1
    union all
    select `mem_id`, '2 私域' as `组别` from mem_tag where 1 = 1 and `买过私域` = 1
    union all
    select `mem_id`, '3 总体' as `组别` from mem_tag where 1 = 1
),
drink as (                       -- 🔴 join mem_day：只取「当天同买」那天的饮品
    select o.`mem_id`, o.`cmdty_code`
         , max(o.`cmdty_name`)          as `cmdty_name`
         , max(o.`three_category_name`) as `三级分类`
         , sum(o.`cmdty_sale_cnt`)      as `件数`
         , count(distinct o.`order_id`) as `订单数`
    from dw_dwm.dwm_mg_order_cmdty_market_wide_d_view o
    join mem_day m on o.`mem_id` = m.`mem_id` and o.`dt` = m.`dt`
    where o.`dt` between '2026-12-01' and '2026-12-21'
      and o.`order_status` = 50 and o.`order_cmdty_situation` <> 2
      and o.`city_name` = '杭州' and o.`coop_pattern_name` = '自营'
      and o.`one_category_name` = '饮品'
    group by o.`mem_id`, o.`cmdty_code`
),
denom as (
    select g.`组别`, sum(d.`件数`) as `组总件数`
    from drink d join grp g on d.`mem_id` = g.`mem_id`
    where 1 = 1 group by g.`组别`
)
select g.`组别`
     , d.`cmdty_code`                                                as `商品编码`
     , max(d.`cmdty_name`)                                           as `商品名称`
     , max(d.`三级分类`)                                              as `三级分类`
     , sum(d.`件数`)                                                  as `饮品件数`
     , count(distinct d.`mem_id`)                                     as `购买人数`
     , round(sum(d.`件数`) * 100.0 / nullif(max(n.`组总件数`), 0), 2)  as `组内占比_pct`
from drink d
join grp g on d.`mem_id` = g.`mem_id`
join denom n on g.`组别` = n.`组别`
where 1 = 1
group by g.`组别`, d.`cmdty_code`, n.`组别`
order by `饮品件数` desc
```

**自检**：这张表的件数合计必须**等于 SQL 1 的「饮品件数」列**（实测 1,660 / 2,990 / 4,622）—— 对得上才证明「当天」限定生效。

**⚠️ 去掉 `join mem_day`、改成 `mem_id in (select mem_id from mem_day)` 就变成「窗口内全部饮品」口径**：件数会从 4,622 涨到 19,759（约 4.3 倍），因为只有 ~1/4 的饮品是当天同买的。**两个口径不能混用，表头写清是哪一个。**

### 7.4 探针：先确认公域单有没有 `mem_id`

```sql
select `first_channel_name`
     , count(distinct `order_id`)                                         as `订单数`
     , count(distinct `mem_id`)                                           as `会员数`
     , sum(case when `mem_id` is null or `mem_id` = 0 then 1 else 0 end) as `mem_id为空行数`
from dw_dwm.dwm_mg_order_cmdty_market_wide_d_view
where `dt` between '2026-12-01' and '2026-12-21'
  and `order_status` = 50 and `order_cmdty_situation` <> 2
  and `city_name` = '杭州' and `coop_pattern_name` = '自营'
group by `first_channel_name`
```

实测（2026-12-23）：公域 2,118,611 单 / 855,680 人、私域 5,431,729 单 / 1,845,504 人，**`mem_id` 空值均为 0** → 按人分渠道组可行。

### 7.5 SQL 3 · 候选饮品的价格画像（成本代理，不给成本数也能算「我方投入」）

> ⚠️ **没有成本/毛利数据**。这里用「件均实付」当**投入代理**（保守、偏高）；对外只能叫「投入 / 让利」，**不能叫「成本」**。
> ⚠️ 赠品由用户运营（即享侧）出钱、不进饮品侧账 → **不要算「占饮品实付的比例」**（饮品不会因此少收），只算「我方花了多少」。

```sql
with base as (
    select o.`cmdty_code`                            as `code`
         , max(o.`cmdty_name`)                       as `nm`
         , max(o.`three_category_name`)              as `cat`
         , sum(o.`cmdty_sale_cnt`)                   as `cnt`
         , count(distinct o.`order_id`)              as `ord`
         , max(o.`cmdty_origin_amt`)                 as `price_list`
         , sum(coalesce(o.`cmdty_pay_amt`, 0))       as `pay`
         , sum(coalesce(o.`new_user_pay_money`, 0))  as `pay_new`
    from dw_dwm.dwm_mg_order_cmdty_market_wide_d_view o
    where o.`dt` between '2026-12-01' and '2026-12-21'
      and o.`order_status` = 50
      and o.`order_cmdty_situation` <> 2
      and o.`city_name` = '杭州'
      and o.`coop_pattern_name` = '自营'
      and o.`cmdty_code` in (
            'SP2277','SP2278','SP2077','SP3446','SP3445',
            'SP4466','SP3256','SP4471','SP4155','SP4437',   -- 10 款推荐饮品
            'SP4386','SP4469'                                -- 要送出去的咖啡液（成本代理）
          )
    group by o.`cmdty_code`
),
gift as (
    select round(sum(`pay`) / nullif(sum(`cnt`), 0), 2) as `咖啡液件均实付`
         , round(max(`price_list`), 2)                   as `咖啡液定价`
    from base
    where 1 = 1 and `code` in ('SP4386','SP4469')
)
select b.`code`                                     as `商品编码`
     , b.`nm`                                       as `商品名称`
     , b.`cat`                                      as `三级分类`
     , b.`cnt`                                      as `件数`
     , round(b.`cnt` / 21.0, 1)                     as `日均件数`
     , b.`ord`                                      as `订单数`
     , round(b.`price_list`, 2)                     as `定价`
     , round(b.`pay`     / nullif(b.`cnt`, 0), 2)   as `件均实付`
     , round(b.`pay_new` / nullif(b.`cnt`, 0), 2)   as `件均用户实付`
     , round(b.`pay` / nullif(b.`cnt`, 0) / nullif(b.`price_list`, 0) * 100, 1) as `实付折扣率_pct`
     , g.`咖啡液定价`                                as `咖啡液定价`
     , g.`咖啡液件均实付`                             as `送出成本代理`
from base b
cross join gift g
where 1 = 1
  and b.`code` in ('SP2277','SP2278','SP2077','SP3446','SP3445',
                   'SP4466','SP3256','SP4471','SP4155','SP4437')
order by `件均实付` desc
```

**实测（2026-12-23）**：10 款 定价 22~25 元、件均实付 9.51~13.27 元、实付折扣率 41.3%~57.9%；**咖啡液件均实付 3.05、定价 4.90**。
**口径提醒**：3.05（21 天 / 杭州自营全部门店 / SP4386+SP4469 合并 / `cmdty_pay_amt`）与 [[杭州进店即享售卖分析-2026年12月]] 附 C 的 2.79（15 天 / 215 家即享店 / 单 SP4386 / `new_user_pay_money`）**不是一套，不能混用**。

---

> 关联：[[SQL经验库]] · [[门店即享渠道价值评估-SP4386]] · [[运营数据分析方法论]] · [[数据字典索引]] · [[杭州进店即享售卖分析-2026年12月]]

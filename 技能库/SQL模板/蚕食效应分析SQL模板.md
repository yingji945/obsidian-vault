---
created: 2026-12-02
updated: 2026-12-02
tags: [技能库, SQL模板, 蚕食分析, 增量分析, 对照组, 分层匹配]
---

# 蚕食效应分析 · SQL 模板

> **适用**：判断「新品/新渠道是否抢了老品/老渠道的生意」——即享咖啡 vs 门店饮品、低价引流品 vs 正装、外卖 vs 堂食、线上 vs 线下
> **来源**：2026-12-02 即享咖啡（SP4386）对门店饮品蚕食分析实战
> **核心结论**：这类问题**必须分层匹配**，不分层一定得出错误结论

---

## 零、开工前必查的三件事

| # | 查什么 | 怎么查 | 影响 |
|:-:|:--|:--|:--|
| 1 | **新老品的分类层级关系** | 跑分类分布 SQL 看 `one/two/three_category_name` | 决定两个金额口径是否重叠、能不能相加 |
| 2 | **新品的识别码** | 问人，或按 `cmdty_code` 枚举 | 多个码要全列出来，漏一个对照组就不干净 |
| 3 | **观察窗口是否够长** | 前后各至少 1 个完整自然月 | 窗口太短，月度波动会盖过真实效应 |

---

## 一、🔴 方法论：为什么必须分层

### 1.1 不分层会得出错误结论

直接对比「买新品的人」和「没买的人」，实测结果：

| 分组 | 人数 | 10月老品人均 | 11月老品人均 | 11月/10月 | 流失率 |
|:--|--:|--:|--:|--:|--:|
| A. 买新品 | 2,355 | **85.03 元** | 63.31 | 74.46% | 31.59% |
| B. 未买 | 2,678,958 | **37.93 元** | 24.23 | 63.89% | 56.43% |

**两组基线差 2.24 倍。** 买新品的人本身就是重度老品用户。此时任何差异都无法区分是「新品造成的」还是「这批人本来就这样」。

### 1.2 更麻烦：相对和绝对方向相反

| 指标 | A 组 | B 组 | 谁更好 |
|:--|--:|--:|:--|
| 相对跌幅 | −25.54% | −36.11% | ✅ A 少跌 |
| 绝对降幅 | −21.72 元 | −13.70 元 | 🔴 A 多降 |

**两个指标给出相反答案**，而且都只是基数不同的数学结果。**不能挑对自己有利的那个去汇报。**

### 1.3 解决方法：按基线消费额分档

在同一档位内比较 A、B，两组基线就一致了。

**分档后基线对齐实测：**

| 档位 | A 组 10月人均 | B 组 10月人均 | 差异 |
|:--|--:|--:|--:|
| <20元 | 13.13 | 12.18 | +7.80% ✅ |
| 20-50元 | 33.22 | 31.24 | +6.34% ✅ |
| 50-100元 | 71.54 | 69.34 | **+3.17%** ✅ |
| 100-200元 | 139.84 | 137.70 | **+1.55%** ✅ |
| 200-400元 | 267.66 | 262.84 | **+1.83%** ✅ |
| ≥400元 | 746.83 | 550.29 | **+35.72%** 🔴 不可用 |

**前 5 档差异降到 8% 以内，分层有效。** 最高档仍差 35.72% 且样本仅 46 人 —— **该档位结论必须丢弃**。

### 1.4 判定标准

| A 组「后/前」 vs B 组「后/前」 | 结论 |
|:--|:--|
| A 明显更低 | 🔴 **蚕食** |
| 接近（±3pp 内）| ⚪ **中性** |
| A 明显更高 | ✅ **正向**（抗跌）|

⚠️ **但「A 更高」不等于「增量」** —— 如果两组都在跌，A 只是跌得少，正确表述是「抗跌/留存改善」，不是「增长」。

---

## 二、标准 SQL

### 2.1 第一步：分类层级验证（必跑）

```sql
select one_category_name
     , two_category_name
     , three_category_name
     , count(distinct cmdty_code)         as 商品数
     , sum(cmdty_sale_cnt)                as 件数
     , round(sum(new_user_pay_money), 2)  as 实付金额
from dw_dwm.dwm_mg_order_cmdty_market_wide_d_view
where dt between '2026-10-01' and '2026-11-30'
  and order_status = 50
  and order_cmdty_situation <> 2
  and (one_category_name = '饮品' or two_category_name = '即享咖啡')
group by one_category_name, two_category_name, three_category_name
order by 件数 desc
```

**看两件事**：
1. 有没有一行同时是「老品大类」+「新品子类」→ 有则两个金额口径重叠，不能相加
2. 新品落在哪个格子 → 决定分组标记怎么写

**实测结果（即享场景）**：

| one_category_name | two_category_name | 商品数 | 件数 |
|:--|:--|--:|--:|
| 饮品 | 现磨咖啡 / 非咖啡 / 经典饮品 | 32 | ~1,177 万 |
| **周边商品** | **即享咖啡** | **7** | **34,222** |

→ `即享咖啡` 挂在 `周边商品` 下，与 `饮品` **完全互斥**，两个口径不重叠、可直接相加。

### 2.2 第二步：不分层粗对比（只看问题，不下结论）

```sql
WITH feature_shops AS (
    SELECT dept_id
    FROM dw_dim.dim_cmdty_shop_feature_d_his
    WHERE dt = date_sub(current_date(), 1)
      AND shop_feature_name = '即享咖啡售卖'
    GROUP BY dept_id
),
base AS (
    SELECT o.dt, o.mem_id, o.order_id, o.cmdty_code
         , o.one_category_name, o.two_category_name
         , COALESCE(o.new_user_pay_money, 0) AS pay_amt
    FROM dw_dwm.dwm_mg_order_cmdty_market_wide_d_view o
    INNER JOIN feature_shops s ON o.dept_id = s.dept_id
    WHERE o.dt BETWEEN '2026-10-01' AND '2026-11-30'
      AND o.order_status = 50
      AND o.order_cmdty_situation <> 2
      AND o.mem_id IS NOT NULL
),
oct_group AS (
    SELECT mem_id
         , MAX(CASE WHEN cmdty_code = 'SP4386' THEN 1 ELSE 0 END) AS is_treat
         , SUM(CASE WHEN one_category_name = '饮品' THEN pay_amt ELSE 0 END)      AS oct_drink_amt
         , COUNT(DISTINCT CASE WHEN one_category_name = '饮品' THEN order_id END) AS oct_drink_ord
    FROM base
    WHERE dt BETWEEN '2026-10-01' AND '2026-10-31'
    GROUP BY mem_id
    HAVING MAX(CASE WHEN cmdty_code = 'SP4386' THEN 1 ELSE 0 END) = 1
        OR MAX(CASE WHEN cmdty_code IN ('SP4339','SP4384','SP4386','SP4387',
                                        'SP4388','SP4379','SP4469')
                    THEN 1 ELSE 0 END) = 0          -- 对照组必须完全没买过即享
),
nov_metrics AS (
    SELECT mem_id
         , SUM(CASE WHEN one_category_name = '饮品' THEN pay_amt ELSE 0 END)      AS nov_drink_amt
         , COUNT(DISTINCT CASE WHEN one_category_name = '饮品' THEN order_id END) AS nov_drink_ord
         , COUNT(DISTINCT order_id)                                               AS nov_ord_cnt
    FROM base
    WHERE dt BETWEEN '2026-11-01' AND '2026-11-30'
    GROUP BY mem_id
),
joined AS (
    SELECT g.mem_id
         , CASE WHEN g.is_treat = 1 THEN 'A. 买新品' ELSE 'B. 未买' END AS user_group
         , g.oct_drink_amt, g.oct_drink_ord
         , COALESCE(n.nov_drink_amt, 0) AS nov_drink_amt
         , COALESCE(n.nov_drink_ord, 0) AS nov_drink_ord
         , CASE WHEN n.mem_id IS NULL THEN 1 ELSE 0 END AS is_lost
    FROM oct_group g
    LEFT JOIN nov_metrics n ON g.mem_id = n.mem_id
    WHERE 1 = 1
)
SELECT user_group                                                              AS `用户分组`
     , COUNT(1)                                                                AS `人数`
     , ROUND(SUM(oct_drink_amt) / COUNT(1), 2)                                 AS `10月老品人均元`
     , ROUND(SUM(nov_drink_amt) / COUNT(1), 2)                                 AS `11月老品人均元`
     , ROUND(SUM(nov_drink_amt) / COUNT(1) - SUM(oct_drink_amt) / COUNT(1), 2) AS `人均变化元`
     , ROUND((SUM(nov_drink_amt) / COUNT(1))
             / NULLIF(SUM(oct_drink_amt) / COUNT(1), 0) * 100, 2)              AS `11月占10月_pct`
     , SUM(is_lost)                                                            AS `流失人数`
     , ROUND(SUM(is_lost) * 100.0 / COUNT(1), 2)                               AS `流失率_pct`
FROM joined
WHERE 1 = 1
GROUP BY user_group
ORDER BY user_group
```

### 2.3 第三步：分层匹配（★ 这版才能下结论）

```sql
WITH feature_shops AS (
    SELECT dept_id
    FROM dw_dim.dim_cmdty_shop_feature_d_his
    WHERE dt = date_sub(current_date(), 1)
      AND shop_feature_name = '即享咖啡售卖'
    GROUP BY dept_id
),
base AS (
    SELECT o.dt, o.mem_id, o.order_id, o.cmdty_code
         , o.one_category_name, o.two_category_name
         , COALESCE(o.new_user_pay_money, 0) AS pay_amt
    FROM dw_dwm.dwm_mg_order_cmdty_market_wide_d_view o
    INNER JOIN feature_shops s ON o.dept_id = s.dept_id
    WHERE o.dt BETWEEN '2026-10-01' AND '2026-11-30'
      AND o.order_status = 50
      AND o.order_cmdty_situation <> 2
      AND o.mem_id IS NOT NULL
),
-- ① 10月：标记是否买新品 + 老品消费额（用于分档）
oct_users AS (
    SELECT mem_id
         , MAX(CASE WHEN cmdty_code = 'SP4386' THEN 1 ELSE 0 END)                AS is_treat
         , SUM(CASE WHEN one_category_name = '饮品' THEN pay_amt ELSE 0 END)      AS oct_drink_amt
         , COUNT(DISTINCT CASE WHEN one_category_name = '饮品' THEN order_id END) AS oct_drink_ord
    FROM base
    WHERE dt BETWEEN '2026-10-01' AND '2026-10-31'
    GROUP BY mem_id
    HAVING MAX(CASE WHEN one_category_name = '饮品' THEN 1 ELSE 0 END) = 1   -- 分档前提：必须先买过老品
),
-- ② 按10月老品消费额分档
oct_tiered AS (
    SELECT mem_id, is_treat, oct_drink_amt, oct_drink_ord
         , CASE WHEN oct_drink_amt <  20 THEN '01. <20元'
                WHEN oct_drink_amt <  50 THEN '02. 20-50元'
                WHEN oct_drink_amt < 100 THEN '03. 50-100元'
                WHEN oct_drink_amt < 200 THEN '04. 100-200元'
                WHEN oct_drink_amt < 400 THEN '05. 200-400元'
                ELSE                          '06. >=400元' END AS oct_tier
    FROM oct_users
    WHERE 1 = 1
),
nov_metrics AS (
    SELECT mem_id
         , SUM(CASE WHEN one_category_name = '饮品' THEN pay_amt ELSE 0 END)      AS nov_drink_amt
         , COUNT(DISTINCT CASE WHEN one_category_name = '饮品' THEN order_id END) AS nov_drink_ord
         , SUM(CASE WHEN two_category_name = '即享咖啡' THEN pay_amt ELSE 0 END)  AS nov_inst_amt
         , COUNT(DISTINCT order_id)                                               AS nov_ord_cnt
    FROM base
    WHERE dt BETWEEN '2026-11-01' AND '2026-11-30'
    GROUP BY mem_id
),
joined AS (
    SELECT t.mem_id, t.oct_tier
         , CASE WHEN t.is_treat = 1 THEN 'A. 买新品' ELSE 'B. 未买' END AS user_group
         , t.oct_drink_amt, t.oct_drink_ord
         , COALESCE(n.nov_drink_amt, 0) AS nov_drink_amt
         , COALESCE(n.nov_drink_ord, 0) AS nov_drink_ord
         , COALESCE(n.nov_inst_amt, 0)  AS nov_inst_amt
         , COALESCE(n.nov_ord_cnt, 0)   AS nov_ord_cnt
         , CASE WHEN n.mem_id IS NULL THEN 1 ELSE 0 END AS is_lost
    FROM oct_tiered t
    LEFT JOIN nov_metrics n ON t.mem_id = n.mem_id
    WHERE 1 = 1
)
SELECT oct_tier                                                                  AS `10月老品消费档位`
     , user_group                                                                AS `用户分组`
     , COUNT(1)                                                                  AS `人数`
     , ROUND(SUM(oct_drink_amt) / COUNT(1), 2)                                   AS `10月老品人均元`
     , ROUND(SUM(oct_drink_ord) * 1.0 / COUNT(1), 2)                             AS `10月老品人均单`
     , ROUND(SUM(nov_drink_amt) / COUNT(1), 2)                                   AS `11月老品人均元`
     , ROUND(SUM(nov_drink_ord) * 1.0 / COUNT(1), 2)                             AS `11月老品人均单`
     , ROUND(SUM(nov_drink_amt) / COUNT(1) - SUM(oct_drink_amt) / COUNT(1), 2)   AS `人均变化元`
     , ROUND((SUM(nov_drink_amt) / COUNT(1))
             / NULLIF(SUM(oct_drink_amt) / COUNT(1), 0) * 100, 2)                AS `11月占10月_pct`
     , SUM(is_lost)                                                              AS `11月流失人数`
     , ROUND(SUM(is_lost) * 100.0 / COUNT(1), 2)                                 AS `11月流失率_pct`
FROM joined
WHERE 1 = 1
GROUP BY oct_tier, user_group
ORDER BY oct_tier, user_group
```

---

## 三、实测基准（2026-10~11 即享咖啡 vs 门店饮品）

> 规模壮大后重跑，用这张表对照，看效应是否随规模变化。

| 档位 | A组人数 | A 11月/10月 | B 11月/10月 | 差(pp) | A流失率 | B流失率 | 差(pp) |
|:--|--:|--:|--:|--:|--:|--:|--:|
| <20元 | 504 | 93.93% | 64.50% | **+29.43** | 58.93% | 71.35% | −12.42 *** |
| 20-50元 | 633 | 73.90% | 56.29% | **+17.61** | 37.44% | 54.35% | −16.91 *** |
| 50-100元 | 503 | 76.71% | 62.53% | **+14.18** | 19.28% | 29.75% | −10.47 *** |
| 100-200元 | 381 | 70.64% | 68.69% | +1.95 | 7.35% | 14.10% | −6.75 *** |
| 200-400元 | 183 | 68.69% | 70.83% | −2.14 | 4.92% | 7.52% | −2.60 ns |
| ≥400元 | 46 | 81.98% | 68.08% | +13.90 | 2.17% | 6.65% | −4.48 ns |

**结论**：无蚕食，但也非增量。**作用集中在低频用户（<100元），100元以上主力层无差异。**

**规模参考**：即享咖啡 7 个码，2 个月 34,222 件 / 18.35 万元，占门店饮品件数 **0.29%**、金额 **0.11%**。体量极小，任何「带动力」的绝对上限都很低。

---

## 四、踩坑记录

| # | ❌ 错 | ✅ 对 | 💡 原因 |
|:-:|:--|:--|:--|
| 1 | 直接对比「买新品」vs「没买」就下结论 | 必须按基线消费额分层 | 实测基线差 2.24 倍，差异全被选择偏差吸收 |
| 2 | 只看相对跌幅或只看绝对降幅 | 两个都列出来 | 实测方向相反（A 相对少跌、绝对多降），挑一个就是操纵 |
| 3 | 分档后不查基线是否对齐 | 每档都要打印两组 10 月人均，差 >8% 就用不了 | 最高档差 35.72%，那行数据完全失真 |
| 4 | 用 `IN (SELECT ...)` 在聚合的 CASE WHEN 里 | 直接硬编码商品码列表 | Spark 报 `IN/EXISTS predicate sub-queries can only be used in Filter/Join` |
| 5 | 对照组只排除目标商品 | 排除**整个新品品类**的所有码 | 只排 SP4386 会让买了其他即享码的人混进对照组 |
| 6 | 用 `COUNT(1)` 当销量 | `SUM(cmdty_sale_cnt)` | `COUNT(1)` 数商品行，多杯订单会被压成 1 |
| 7 | 「A 组更抗跌」直接说成「带来增量」 | 说「抗跌/留存改善」 | 两组都在跌，A 只是跌得少，不是涨 |
| 8 | 分档用全部人群 | 只用「买过老品」的人分档 | 没买过老品的人金额为 0，分不进有意义档位 |

---

## 五、观察性数据的天花板

这套方法能证明**关联**，不能证明**因果**。分档只控制了「基线消费额」一个变量，控制不了：

- 品牌忠诚度
- 门店距离
- 新品尝鲜倾向
- 是否被其他活动触达

**「买新品的人留存更好」是关联；「新品让用户留存更好」是因果。前者有证据，后者没有。**

要把关联升级为因果，只有随机实验：同一批门店随机给一部分用户新品，控制组不给，看后续老品复购差异。

---

## 六、规模壮大后要复查的

| # | 复查项 | 触发条件 |
|:-:|:--|:--|
| 1 | 效应是否随渗透率变化 | 即享件数占比从 0.29% 涨到 1% 以上时 |
| 2 | 分档阈值是否需要调整 | 当某档 A 组人数 >1000，可细分更细档位 |
| 3 | 100-400 元主力层为何无效应 | 规模变大后重跑，看是否还是无差异 |
| 4 | 是否出现跨月延迟效应 | 现在只看次月，可扩到 T+2、T+3 月 |

---

关联：[[技能库索引]] · [[SQL经验库]] · [[门店即享复购分析SQL模板]] · [[广告归因分析SQL模板]] · [[渠道层级总览]] · [[运营数据分析方法论]] · [[数据字典索引]]

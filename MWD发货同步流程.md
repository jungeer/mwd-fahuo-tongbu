# MWD 发货同步流程

①② 挂在每一轮同步上，每天 37 轮都会查。③ 不进这个分支：异常按天算，只在每天 **08:50** 通知一次。

08:50 这一轮若同时有 ①②，与 ③ 合成同一条消息；其余 36 轮只有 ①②。只有「是」分支产生通知，否则这一单静默跳过。

## 每轮同步

每天 37 轮：08:50、09:00–18:40 每 20 分钟、19:00–23:00 整点、23:45。这一路只处理跟踪号和状态。

```mermaid
flowchart TD
  T(["定时触发<br/>每天 37 轮"]):::term
  A["A · MWD 发货报表<br/>飞书电子表格 · 物流维护"]:::src
  R["读取 A 全表<br/>按「销售单号」对齐 B"]:::act
  D{"B 里有这张单？"}:::dec
  N["新增一行<br/>写 12 个同步字段<br/>5 个人工字段留空"]:::act
  U["覆盖白名单字段<br/>人工字段一律不碰"]:::act
  J["本轮对齐完成"]:::dec

  K{"跟踪号<br/>空 → 有值？"}:::dec
  KD["① 创建日期 = 同步当天<br/>提货时间自动 +3 天"]:::act

  SV{"状态<br/>已下单 → 非已下单？"}:::dec
  SVD["② 记状态变更日志<br/>旧值 / 新值 / 时间"]:::act

  MG["①② 合成一条消息<br/>无变动不发"]:::noti
  LG["写同步日志<br/>轮次 / 处理条数 / 变更条数"]:::act
  E(["本轮结束"]):::term

  T --> R
  A --> R
  R --> D
  D -- 否 --> N --> J
  D -- 是 --> U --> J
  J --> K
  K -- 是 --> KD --> MG
  J --> SV
  SV -- 是 --> SVD --> MG
  MG --> LG --> E

  classDef term fill:#E4EFE5,stroke:#346B47,color:#21422B,stroke-width:1px
  classDef src fill:#E6EDF8,stroke:#1E4B8F,color:#17202A,stroke-width:1px
  classDef act fill:#FFFFFF,stroke:#B9C2BD,color:#17202A,stroke-width:1px
  classDef dec fill:#F4F5F2,stroke:#3C4A54,color:#17202A,stroke-width:1px
  classDef noti fill:#FBF1D6,stroke:#9A6406,color:#4A3005,stroke-width:1px
```

## 异常通知

只在每天 08:50 跑一次。不从「本轮对齐完成」分支出去，其余 36 轮不查、不发。

```mermaid
flowchart TD
  EX0(["每天 08:50<br/>只通知这一次"]):::term
  EXS["扫描 B<br/>提货时间已到期的单"]:::act
  EX{"提货时间 ≤ 今天<br/>且 仍为已下单？"}:::dec
  EXD["③ 标记异常<br/>超期天数 = 今天 − 提货时间"]:::bad
  EXM["并入 08:50 这一条消息<br/>当天不再重复"]:::noti

  EX0 --> EXS --> EX
  EX -- 是 --> EXD --> EXM

  classDef term fill:#E4EFE5,stroke:#346B47,color:#21422B,stroke-width:1px
  classDef act fill:#FFFFFF,stroke:#B9C2BD,color:#17202A,stroke-width:1px
  classDef dec fill:#F4F5F2,stroke:#3C4A54,color:#17202A,stroke-width:1px
  classDef noti fill:#FBF1D6,stroke:#9A6406,color:#4A3005,stroke-width:1px
  classDef bad fill:#F7E5E2,stroke:#9C2B21,color:#7A2118,stroke-width:1px
```

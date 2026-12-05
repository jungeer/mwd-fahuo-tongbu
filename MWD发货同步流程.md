# MWD 发货同步流程

①② 挂在每一轮同步上，每天 **09:30、14:30** 各跑一轮。③ 不进下午那一轮：异常按天算，只在每天 **09:30** 通知一次。

09:30 这一轮若同时有 ①②，与 ③ 合成同一条消息；14:30 只有 ①②。只有「是」分支产生通知，否则这一单静默跳过。

读 A 时先过滤：**Order Type =「Influencer Order」的整单忽略**，不新建、不更新、不进 ①②③。

## 每轮同步

每天 2 轮：09:30、14:30。这一路只处理 Tracking No. and Status。

```mermaid
flowchart TD
  T(["定时触发<br/>每天 09:30 / 14:30"]):::term
  A["A · MWD 发货报表<br/>飞书电子表格 · 物流维护"]:::src
  R["读取 A 全表"]:::act
  F{"Order Type<br/>= Influencer Order?"}:::dec
  SKIP["忽略本单<br/>不写 B · 不通知"]:::skip
  D{"B 里有这张单？"}:::dec
  N["新增一行<br/>写 8 个同步字段<br/>7 个人工字段留空"]:::act
  U["覆盖白名单字段<br/>人工字段一律不碰"]:::act
  J["本轮对齐完成"]:::dec

  K{"Tracking No.<br/>empty → filled?"}:::dec
  KD["① Create Date = sync day<br/>Pickup Date = +3 days"]:::act

  SV{"Status<br/>Ordered → Not Ordered?"}:::dec
  SVD["② 记状态变更日志<br/>旧值 / 新值 / 时间"]:::act

  MG["①② 合成一条消息<br/>无变动不发"]:::noti
  LG["写同步日志<br/>轮次 / 处理条数 / 变更条数"]:::act
  E(["本轮结束"]):::term

  T --> R
  A --> R
  R --> F
  F -- Yes --> SKIP
  F -- No --> D
  D -- No --> N --> J
  D -- Yes --> U --> J
  J --> K
  K -- Yes --> KD --> MG
  J --> SV
  SV -- Yes --> SVD --> MG
  MG --> LG --> E

  classDef term fill:#E4EFE5,stroke:#346B47,color:#21422B,stroke-width:1px
  classDef src fill:#E6EDF8,stroke:#1E4B8F,color:#17202A,stroke-width:1px
  classDef act fill:#FFFFFF,stroke:#B9C2BD,color:#17202A,stroke-width:1px
  classDef dec fill:#F4F5F2,stroke:#3C4A54,color:#17202A,stroke-width:1px
  classDef noti fill:#FBF1D6,stroke:#9A6406,color:#4A3005,stroke-width:1px
  classDef skip fill:#F4F5F2,stroke:#8A9498,color:#6E7A80,stroke-width:1px
```

## 异常通知

只在每天 09:30 跑一次。不从「本轮对齐完成」分支出去，14:30 不查、不发。异常扫描只看 B 里已同步的单（Influencer Order本来就不会进 B）。

```mermaid
flowchart TD
  EX0(["每天 09:30<br/>只通知这一次"]):::term
  EXS["Scan B<br/>Pickup Date due"]:::act
  EX{"Pickup Date ≤ today<br/>and still Ordered?"}:::dec
  EXD["③ mark abnormal<br/>Overdue Days = today − Pickup Date"]:::bad
  EXM["并入 09:30 这一条消息<br/>当天不再重复"]:::noti

  EX0 --> EXS --> EX
  EX -- Yes --> EXD --> EXM

  classDef term fill:#E4EFE5,stroke:#346B47,color:#21422B,stroke-width:1px
  classDef act fill:#FFFFFF,stroke:#B9C2BD,color:#17202A,stroke-width:1px
  classDef dec fill:#F4F5F2,stroke:#3C4A54,color:#17202A,stroke-width:1px
  classDef noti fill:#FBF1D6,stroke:#9A6406,color:#4A3005,stroke-width:1px
  classDef bad fill:#F7E5E2,stroke:#9C2B21,color:#7A2118,stroke-width:1px
```

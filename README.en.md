# Fundamental IT Engineer Examination — Error Notes

[中文](README.md) | [日本語](README.ja.md) | **English**

> **Passed (complete).** Notes on the 19 questions I got wrong while preparing; no longer updated. Most mistakes came from mixing up similar terms, so this is a keyword quick reference (exam terms kept in Japanese).

## Information security

| Keyword | Concept |
|---|---|
| Detect, notify | IDS |
| Block, prevent | IPS |
| Path, parent directory | Directory traversal |
| Random / abnormal input, finding flaws | Fuzzing (ファジング) |
| Existed at a time, not tampered with | Time-stamping service |
| Insurance, outsourcing | Risk transfer |
| Stop the cause of the risk | Risk avoidance |

## Service management and BCP

| Term | Meaning |
|---|---|
| Incident | Unplanned interruption, quality drop, or event that may affect the service |
| Problem | Root cause of incidents |
| RTO / RPO | Target time to recover / how far back data loss is acceptable |
| MTBF / MTTR | Mean time between failures / mean time to repair |

## Project management charts

| Chart | Shows |
|---|---|
| Gantt chart (ガントチャート) | Schedule and progress |
| Trend chart (トレンドチャート) | Trend of progress vs. budget spent |
| PERT / arrow diagram | Task order, critical path |
| WBS / RAM | Work breakdown / who is responsible for what |

## Laws and standards bodies

| Keyword | Concept |
|---|---|
| Movables, device with software built into ROM | Product Liability Act (software or data alone is normally not covered) |
| RFC, internet technical specifications | IETF |
| LAN, wireless, IEEE 802 | IEEE |
| US standards / US technical standards, security guidelines | ANSI / NIST |

## Software testing

| Term | Key point |
|---|---|
| Statement coverage (命令網羅) | Every statement runs at least once |
| Decision coverage (判定条件網羅) | Every branch is taken True and False (stronger than statement coverage) |
| Multiple condition coverage (複数条件網羅) | All combinations of sub-conditions (TT, TF, FT, FF) |
| Equivalence partitioning / boundary values | One value per group / values just around boundaries |
| Driver / stub | Fake upper module for bottom-up / fake lower module for top-down |

For this question, decision coverage needs 2 test cases (all True, all False). More may be needed when decisions depend on each other or their conditions are related.

## Calculation questions

- **Complexity**: size ×10 → O(n) ×10, O(n²) ×100, O(n³) ×1000; account for machine speed last
- **Expected value**: size × defect rate × discovery rate × category share × unit cost (e.g. 2000 × 0.04 × 0.2 × 0.2 × ¥2M = ¥6.4M)
- **SQL implicit join**: `FROM 学生, 学部 WHERE 所属 = 学部名` equals an INNER JOIN; watch which table each column belongs to

## Question images

| # | Topic | # | Topic |
|---|---|---|---|
| [01](images/01_模拟电压数字化_量化误差.jpeg) | A/D conversion, quantization error | [11](images/11_目录遍历攻击_DirectoryTraversal.jpeg) | Directory traversal |
| [02](images/02_BCP业务持续计划_RTO恢复时间目标.jpeg) | BCP, RTO | [12](images/12_模糊测试_Fuzzing.jpeg) | Fuzzing |
| [03](images/03_制造物责任法_嵌入式软件瑕疵.png) | Product Liability Act | [13](images/13_命令網羅_判定条件網羅_網羅度比較.jpeg) | Statement vs. decision coverage |
| [04](images/04_IDS入侵检测系统.jpeg) | IDS | [14](images/14_判定条件網羅_複数条件網羅_テストデータ.jpeg) | Multiple condition coverage |
| [05](images/05_风险应对_风险规避.jpeg) | Risk avoidance | [15](images/15_ブラックボックステスト_同値分割_境界値分割.jpeg) | Equivalence / boundary values |
| [06](images/06_服务管理_Incident事件管理.jpeg) | Incident management | [16](images/16_ドライバ_スタブ_結合テスト.jpeg) | Driver, stub |
| [07](images/07_趋势图_进度与预算消耗.jpeg) | Trend chart | [17](images/17_判定条件網羅_最小テストケース数.jpeg) | Minimum test cases |
| [08](images/08_时间戳服务_电子数据存在性证明.jpeg) | Time-stamping service | [18](images/18_SQL_暗黙的JOIN_WHERE.jpeg) | SQL implicit join |
| [09](images/09_IETF_RFC互联网标准化组织.png) | IETF, RFC | [19](images/19_初年度修正費用_期待値計算.jpeg) | Expected value |
| [10](images/10_联立一次方程式_计算量与处理时间.jpeg) | Complexity | | |

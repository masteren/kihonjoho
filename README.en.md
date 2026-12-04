# Fundamental Information Technology Engineer Examination — Error Notes

[中文](README.md) | [日本語](README.ja.md) | **English**

> **Status: passed (complete)** — an archive of the questions I got wrong and my review notes while preparing for the exam. No longer updated.
> Scope: 19 missed questions covering information security, service management, project management, math, basic theory, laws and standards bodies, software testing, SQL and expected-value calculations.

Looking at the mistakes together, they weren't caused by weak calculation skills but concentrated on **telling terms apart** and **classifying concepts**. Especially in information security, service management and project management, questions rarely ask about difficult principles; they test whether you can accurately distinguish similar concepts.

Japanese exam terms are kept as they appear on the exam, with English explanations.

---

## Contents

- [1. Areas to review first](#1-areas-to-review-first)
  - [1-1. Information security](#1-1-information-security)
  - [1-2. Service management and BCP](#1-2-service-management-and-bcp)
  - [1-3. Project management charts](#1-3-project-management-charts)
  - [1-4. Math and computational complexity](#1-4-math-and-computational-complexity)
  - [1-5. Basic theory](#1-5-basic-theory)
- [2. Main problems the mistakes revealed](#2-main-problems-the-mistakes-revealed)
- [3. Recommended review order](#3-recommended-review-order)
- [4. One-week review plan](#4-one-week-review-plan)
- [5. Minimum review checklist](#5-minimum-review-checklist)
- [6. Intellectual property, related laws and standards bodies](#6-intellectual-property-related-laws-and-standards-bodies)
- [7. Software testing techniques](#7-software-testing-techniques)
- [8. SQL data manipulation](#8-sql-data-manipulation)
- [9. Expected value calculation](#9-expected-value-calculation)
- [10. Closing](#10-closing)
- [Appendix: index of question images](#appendix-index-of-question-images)

---

## 1. Areas to review first

### 1-1. Information security

**Priority: highest.** Information security had the largest share of my mistakes and was clearly my weakest area at the time.

The main problem wasn't a complete lack of understanding but mixing up terms with similar functions — the boundaries between detection, prevention, proof, attack techniques and risk responses weren't clear enough.

**What to review:**

| Category | Content |
|---|---|
| Attack techniques | SQL injection, directory traversal, cross-site scripting, brute force, DoS / DDoS |
| Detection and defense | IDS, IPS, firewall, WAF, antivirus, vulnerability assessment, fuzzing (ファジング) |
| Authentication and proof | Digital signatures, digital certificates, time-stamping services, hashes, public-key cryptography |
| Risk management | Risk avoidance, risk reduction, risk transfer, risk acceptance |

**Tip:** don't just memorize definitions; use the **keyword method**.

| Keyword | Concept |
|---|---|
| Detect, notify | IDS |
| Block, prevent | IPS |
| Path, file, parent directory | Directory traversal |
| Random input, abnormal input, finding vulnerabilities | Fuzzing |
| Existed at a certain time, not tampered with | Time-stamping service |
| Insurance, outsourcing | Risk transfer |
| Stop the cause of the risk | Risk avoidance |

> Reviewing this area on its own for 20–30 minutes a day over several days works better than covering a lot at once.

**Related questions:**
[04 IDS](images/04_IDS入侵检测系统.jpeg) ·
[05 Risk avoidance](images/05_风险应对_风险规避.jpeg) ·
[08 Time-stamping service](images/08_时间戳服务_电子数据存在性证明.jpeg) ·
[11 Directory traversal](images/11_目录遍历攻击_DirectoryTraversal.jpeg) ·
[12 Fuzzing](images/12_模糊测试_Fuzzing.jpeg)

---

### 1-2. Service management and BCP

**Priority: high.** This area has many terms, and intuition from your native language isn't always reliable.

**Problems at the time:**

- I understood the scope of an "incident" too narrowly.
- I couldn't reliably distinguish recovery terms such as BCP, RTO, MTBF and MTTR.
- I tended to guess from the literal wording instead of the exam's fixed definitions.

**What to review:** incident (インシデント), problem management (問題管理), change management (変更管理), service level management, BCP, RTO, RPO, MTBF, MTTR.

**Tip:** build a **term comparison table** instead of memorizing terms in isolation.

| Term | Key point |
|---|---|
| Incident | An unplanned interruption, a drop in service quality, or an event that may affect the service |
| Problem | The root cause behind incidents |
| RTO | Target time until recovery |
| RPO | Up to which point in time data loss is acceptable |
| MTBF | How long, on average, between failures |
| MTTR | How long, on average, a repair takes |

> Attach a simple example to each term. Memorizing only the English abbreviations is easy to forget.

**Related questions:**
[02 BCP / RTO](images/02_BCP业务持续计划_RTO恢复时间目标.jpeg) ·
[06 Incident management](images/06_服务管理_Incident事件管理.jpeg)

---

### 1-3. Project management charts

**Priority: medium.** These questions aren't hard, but all the options look like "progress management", which makes them easy to get wrong.

**What to review:** Gantt chart (ガントチャート), trend chart (トレンドチャート), PERT, arrow diagram (アローダイアグラム), WBS, RAM.

**Tip:** instead of long definitions, remember **what each chart is for**.

| Chart | What it shows |
|---|---|
| Gantt chart | Task schedule and progress |
| Trend chart | Trends in progress and budget consumption |
| PERT / arrow diagram | Task order and the critical path |
| WBS | Breakdown of the work |
| RAM | Who is responsible for what |

> Visual memory works well here: "people and responsibilities" → RAM; "trends in progress and budget" → trend chart.

**Related question:** [07 Trend chart](images/07_趋势图_进度与预算消耗.jpeg)

---

### 1-4. Math and computational complexity

**Priority: medium.** There weren't many math questions, but the mistakes showed I needed more care with proportional relationships and orders of complexity.

**Problems at the time:**

- Treating "N times" as a linear change.
- Not immediately switching to complexity thinking on seeing "proportional to the cube".

**What to review:** proportions, exponential growth, O(n) / O(n²) / O(n³), how processing time relates to data size.

**Fixed steps:**

1. What was the original size?
2. What is the new size?
3. By how many times did the size grow?
4. Does time grow linearly, quadratically or cubically?
5. Finally, account for the computer becoming faster or slower.

For example, when the size grows 10 times:

| Complexity | Change in time |
|---|---|
| O(n) | 10× |
| O(n²) | 100× |
| O(n³) | 1000× |

**Related question:** [10 Complexity of simultaneous linear equations](images/10_联立一次方程式_计算量与处理时间.jpeg)

---

### 1-5. Basic theory

**Priority: medium to low.** The A/D conversion question showed some shakiness in basic theory, but it wasn't the biggest problem.

**What to review:** analog vs. digital, quantization error, sampling, encoding, effects of noise.

**Tip:** focus on the **pros and cons of digitization**.

| | Content |
|---|---|
| Pros | Easy to process, easy to transmit and store, more resistant to noise |
| Cons | Quantization error occurs; continuous information is discretized |

**Related question:** [01 Digitizing an analog voltage and quantization error](images/01_模拟电压数字化_量化误差.jpeg)

---

## 2. Main problems the mistakes revealed

### Problem 1: not distinguishing similar terms clearly

This was the main problem. For example:

- IDS vs. IPS
- Risk avoidance, reduction and transfer
- RTO, MTBF and MTTR
- RAM, Gantt chart and trend chart

These questions are decided by keywords, not by feel. When reviewing, learn terms **by comparison**, not one at a time.

### Problem 2: understanding the Japanese terms but not fixing the exam definitions

Some terms seem understandable, but the exam asks about their fixed definitions.

For example, an incident isn't only a complete system outage; it also includes a drop in service quality, and even states that may affect the service in the future.

So reviewing can't rely on native-language intuition; you need to learn the standard wording used in IPA exams.

### Problem 3: missing conditions in calculation questions

The math itself isn't complicated, but you need to watch the constraints in the question, such as:

- proportional to the cube of the number of unknowns
- the computer becomes 4 times faster

Getting these wrong usually isn't about not knowing how to calculate, but about not organizing the conditions step by step.

---

## 3. Recommended review order

| Priority | Area | Order of focus | Goal |
|---|---|---|---|
| 1 | Information security | Attack techniques → security tools → authentication / encryption / proof → risk management | Identify the term immediately from a keyword |
| 2 | Service management and BCP | Incident / problem / change → SLA / SLM → BCP → RTO / RPO / MTBF / MTTR | Clearly separate service anomalies, recovery targets and failure metrics |
| 3 | Project management charts | Gantt chart → trend chart → PERT → WBS → RAM | Pick the chart name from its purpose |
| 4 | Math and basic theory | Proportions → O notation → A/D conversion → quantization error | List the conditions before calculating; don't rely on intuition |

---

## 4. One-week review plan

| Days | Area | How |
|---|---|---|
| Day 1–2 | Information security | Make a table of easily confused terms; write one keyword per term; solve 20–30 multiple-choice questions |
| Day 3 | Service management and BCP | Tabulate abbreviations and meanings; give each term an example; focus on service management questions |
| Day 4 | Project management charts | Summarize "chart name, what it shows, keywords" in one table; solve chart questions |
| Day 5 | Math and basic theory | Practice how time multiplies under O(n) / O(n²) / O(n³); review analog, digital, sampling and quantization error |
| Day 6–7 | Mixed practice and reviewing mistakes | Redo the areas of past mistakes; if the same type is still wrong, go back to the term table; at the end, look only at keywords and confusing points |

> The point of Day 6–7 isn't to do lots of new questions, but to check whether the same types still trip you up.

---

## 5. Minimum review checklist

If time is short, review at least these:

- [ ] Information security attack techniques
- [ ] IDS / IPS / WAF / fuzzing
- [ ] Risk avoidance, reduction, transfer, acceptance
- [ ] Time stamps, digital signatures, hashes, digital certificates
- [ ] Incident, problem, RTO, RPO, MTBF, MTTR
- [ ] Gantt chart, trend chart, RAM, WBS, PERT
- [ ] How time changes under O(n) / O(n²) / O(n³)
- [ ] A/D conversion and quantization error
- [ ] Product Liability Act, RFC, IETF and other laws and standards bodies

---

## 6. Intellectual property, related laws and standards bodies

Both of these questions belong to "intellectual property, related laws and others". They aren't calculations but typical questions about terms and systems.

### 6-1. The Product Liability Act and software / data

Question: when software or data is defective, which falls under the Product Liability Act (製造物責任法)?

**Key points:**

- The act mainly covers "manufactured or processed movables" — tangible goods that were made or processed.
- Software or data by itself is normally not a "product" under the act.
- But if the software is burned into ROM and built into a device sold as part of that device, the "device with built-in software" is covered.

| Keyword | Judgment |
|---|---|
| Software alone | Normally not covered by the PL Act |
| Data alone | Normally not covered by the PL Act |
| Downloaded data | Normally not covered by the PL Act |
| A device with built-in software in ROM | Covered |

**Correct answer: an embedded device with software built into ROM.**

**Related question:** [03 Product Liability Act](images/03_制造物责任法_嵌入式软件瑕疵.png)

### 6-2. RFC and IETF

Question: which organization sets internet technical standards and publishes specifications as RFCs?

**Key point:** RFCs are documents of internet-related technical specifications; the IETF standardizes internet technologies and publishes RFCs.

Easily confused organizations:

| Organization | Key point |
|---|---|
| ANSI | US national standards |
| IEEE | Electrical, electronic, LAN and wireless standards, e.g. IEEE 802 |
| IETF | Internet technical standards, RFCs |
| NIST | US National Institute of Standards and Technology; security standards, technical guidelines, etc. |

**Correct answer: IETF.**

**Related question:** [09 IETF / RFC](images/09_IETF_RFC互联网标准化组织.png)

### 6-3. Extra review tip

Make a small table for laws and standards bodies too. This area isn't the most frequent, but it's almost all fixed pairings, so it's easy to gain points in little time.

| Keyword | Concept |
|---|---|
| Product Liability Act, movables, embedded devices | PL Act |
| RFC, internet technical specifications | IETF |
| LAN, wireless, IEEE 802 | IEEE |
| US standards | ANSI |
| US technical standards, security guidelines | NIST |

---

## 7. Software testing techniques

All mistakes in this part come from "testing, review and correction" — a weak area I hadn't organized before.

### 7-1. White-box testing: statement coverage vs. decision coverage

Both are white-box coverage criteria, but they aren't on the same level.

| Term | Definition | Keywords |
|---|---|---|
| Statement coverage (命令網羅) | Every statement runs at least once | statement, execute |
| Decision coverage (判定条件網羅) | Every branch is taken once (both True and False) | branch, True / False |

**Key relationship: decision coverage is stronger than statement coverage.**

Why: if a branch contains no statements, statement coverage can't detect it, but decision coverage can. So satisfying decision coverage always satisfies statement coverage, but not the other way round.

**Related question:** [13 Comparing coverage](images/13_命令網羅_判定条件網羅_網羅度比較.jpeg)

### 7-2. Decision coverage vs. multiple condition coverage

| Term | Definition |
|---|---|
| Decision coverage (判定条件網羅) | Each decision as a whole is True once and False once |
| Multiple condition coverage (複数条件網羅) | Every combination of the sub-conditions in each decision (TT, TF, FT, FF) is covered |

For the condition `A>6 or B=0`:

- Decision coverage: the whole condition needs to be True once and False once
- Multiple condition coverage: needs all four combinations (A>6=T, B=0=T), (T,F), (F,T), (F,F)

Upgrading from decision coverage to multiple condition coverage means adding test data that produces new combinations of the sub-conditions.

**Related question:** [14 Adding test data](images/14_判定条件網羅_複数条件網羅_テストデータ.jpeg)

### 7-3. Minimum number of test cases for decision coverage

Rule (for this question): in this question's flowchart, there is an input that makes every decision True at once and another that makes every decision False at once, so decision coverage needs only **2 test cases** — one where every decision takes the True path, and one where every decision takes the False path.

For a flowchart with 2 decision nodes:

- Test case 1: both decisions go True
- Test case 2: both decisions go False

Minimum number of test cases for this question = **2** (it doesn't depend on how many branches there are, only on whether every branch can be covered).

> Note: two tests are enough only when both of those inputs exist. If a later decision is reached only after a particular outcome of an earlier one, or the decisions' conditions are related (for example, decisions on `X`, `Y` and `X XOR Y`), you can't make them all True or all False at once, and three or more tests may be needed. In general, trace the paths in the flowchart and choose test cases so that each decision's True and False outcomes each appear at least once.

**Related question:** [17 Minimum number of test cases](images/17_判定条件網羅_最小テストケース数.jpeg)

### 7-4. Black-box testing: equivalence partitioning vs. boundary value analysis

| Technique | Definition | Keywords |
|---|---|---|
| Equivalence partitioning (同値分割) | Split the input range into equivalent groups and pick one representative value per group | group, representative value |
| Boundary value analysis (境界値分割) | Take test data just before and after each group's boundaries | boundary, edge |

Black-box testing looks only at inputs and outputs, without checking the program's internal structure.

**Related question:** [15 Equivalence partitioning / boundary values](images/15_ブラックボックステスト_同値分割_境界値分割.jpeg)

### 7-5. Drivers vs. stubs

In integration testing, not every module is finished at once, so "fake modules" stand in for the unfinished parts.

| Term | Used in | Stands in for | Role |
|---|---|---|---|
| Driver (ドライバ) | Bottom-up testing | A temporary upper module | Passes arguments to and calls the lower module |
| Stub (スタブ) | Top-down testing | A temporary lower module | Returns suitable values when called by the upper module |

**How to remember:**

- Bottom-up → the upper part isn't ready → you need a fake "boss" → **driver**
- Top-down → the lower part isn't ready → you need a fake "subordinate" → **stub**

**Related question:** [16 Driver / stub](images/16_ドライバ_スタブ_結合テスト.jpeg)

---

## 8. SQL data manipulation

### 8-1. Implicit join in SQL (comma join)

The SQL in the question:

```sql
SELECT 氏名 FROM 学生, 学部
WHERE 所属 = 学部名 AND 学部.住所 = '新宿'
```

(学生 = students, 学部 = faculties, 氏名 = name, 所属 = faculty the student belongs to, 学部名 = faculty name, 住所 = address)

**Reading it:**

- `FROM 学生, 学部` is an implicit CROSS JOIN, filtered by the WHERE conditions
- `所属 = 学部名` is the join condition (equivalent to INNER JOIN ON)
- `学部.住所 = '新宿'` is the filter condition

**Steps:**

1. First find the faculty names where `学部.住所 = '新宿'`: 工 (engineering) and 理 (science)
2. Then find the students who belong to 工 or 理: 情報太郎 (工) and 応用花子 (理)

> **Watch out:** don't look at the students' own address column; look at the faculty table's address column and match through the 所属 column.

**Related question:** [18 Implicit JOIN](images/18_SQL_暗黙的JOIN_WHERE.jpeg)

---

## 9. Expected value calculation

### 9-1. Expected repair cost in the first year

This is a standard "expected value = probability × amount" calculation with fixed steps.

**Conditions in the example:**

| Condition | Value |
|---|---|
| Program size | 2,000 k steps |
| Latent defect rate | 0.04 defects / k steps |
| Annual discovery rate | 20 % / year |
| Share of high-impact defects | 20 % |
| Share of low-impact defects | 80 % |
| Repair cost, high impact | ¥2,000,000 |
| Repair cost, low impact | ¥500,000 |
| First-year policy | Repair only high-impact defects |

**Calculation:**

1. Total latent defects: 2000 × 0.04 = **80**
2. Defects found in the first year: 80 × 0.2 = **16**
3. High-impact among them: 16 × 0.2 = **3.2**
4. First-year repair cost: 3.2 × ¥2,000,000 = **¥6,400,000**

> **Note:** the question says only high-impact defects are repaired in the first year, so low-impact costs aren't included.

**Fixed steps:** size × defect rate → total latent defects → × discovery rate → found in year one → × category share → × unit cost.

**Related question:** [19 Expected value](images/19_初年度修正費用_期待値計算.jpeg)

---

## 10. Closing

The biggest problem these mistakes revealed was that I roughly knew the basic concepts but the boundaries between similar terms weren't clear.

What works isn't memorizing answers question by question, but reviewing by **area + easily confused concepts + keywords**. Information security and service management should be strengthened first; laws and standards bodies can be memorized quickly with a small table, which takes little time and yields steady points. Once the term comparisons are organized, accuracy on these questions improves noticeably.

**Complete: passed the Fundamental Information Technology Engineer Examination.**

This repository ends here and is kept as a record of my preparation. The categories, term tables and fixed solving steps above should still be useful for others preparing for the exam — especially the keyword method, which paid off the most in my whole review.

Good luck to everyone taking the exam.

---

## Appendix: index of question images

| # | Topic | Section | Image |
|---|---|---|---|
| 01 | Digitizing an analog voltage, quantization error | [Basic theory](#1-5-basic-theory) | [view](images/01_模拟电压数字化_量化误差.jpeg) |
| 02 | BCP, RTO (recovery time objective) | [Service management and BCP](#1-2-service-management-and-bcp) | [view](images/02_BCP业务持续计划_RTO恢复时间目标.jpeg) |
| 03 | Product Liability Act, defects in embedded software | [Laws and standards bodies](#6-intellectual-property-related-laws-and-standards-bodies) | [view](images/03_制造物责任法_嵌入式软件瑕疵.png) |
| 04 | IDS (intrusion detection system) | [Information security](#1-1-information-security) | [view](images/04_IDS入侵检测系统.jpeg) |
| 05 | Risk response, risk avoidance | [Information security](#1-1-information-security) | [view](images/05_风险应对_风险规避.jpeg) |
| 06 | Service management, incident management | [Service management and BCP](#1-2-service-management-and-bcp) | [view](images/06_服务管理_Incident事件管理.jpeg) |
| 07 | Trend chart, progress and budget consumption | [Project management charts](#1-3-project-management-charts) | [view](images/07_趋势图_进度与预算消耗.jpeg) |
| 08 | Time-stamping service, proof that electronic data existed | [Information security](#1-1-information-security) | [view](images/08_时间戳服务_电子数据存在性证明.jpeg) |
| 09 | IETF, RFC (internet standards body) | [Laws and standards bodies](#6-intellectual-property-related-laws-and-standards-bodies) | [view](images/09_IETF_RFC互联网标准化组织.png) |
| 10 | Simultaneous linear equations, complexity and processing time | [Math and complexity](#1-4-math-and-computational-complexity) | [view](images/10_联立一次方程式_计算量与处理时间.jpeg) |
| 11 | Directory traversal attack | [Information security](#1-1-information-security) | [view](images/11_目录遍历攻击_DirectoryTraversal.jpeg) |
| 12 | Fuzzing | [Information security](#1-1-information-security) | [view](images/12_模糊测试_Fuzzing.jpeg) |
| 13 | Statement coverage, decision coverage, comparing coverage | [Software testing](#7-software-testing-techniques) | [view](images/13_命令網羅_判定条件網羅_網羅度比較.jpeg) |
| 14 | Decision coverage, multiple condition coverage, test data | [Software testing](#7-software-testing-techniques) | [view](images/14_判定条件網羅_複数条件網羅_テストデータ.jpeg) |
| 15 | Black-box testing, equivalence partitioning, boundary values | [Software testing](#7-software-testing-techniques) | [view](images/15_ブラックボックステスト_同値分割_境界値分割.jpeg) |
| 16 | Driver, stub, integration testing | [Software testing](#7-software-testing-techniques) | [view](images/16_ドライバ_スタブ_結合テスト.jpeg) |
| 17 | Decision coverage, minimum number of test cases | [Software testing](#7-software-testing-techniques) | [view](images/17_判定条件網羅_最小テストケース数.jpeg) |
| 18 | SQL implicit JOIN, WHERE | [SQL data manipulation](#8-sql-data-manipulation) | [view](images/18_SQL_暗黙的JOIN_WHERE.jpeg) |
| 19 | First-year repair cost, expected value | [Expected value](#9-expected-value-calculation) | [view](images/19_初年度修正費用_期待値計算.jpeg) |

# Cyber Risk Assessment and Incident Response Plan <br/>for an APRA-Regulated Health Insurer: <br/>Informed by a 2022 Data Breach

受 APRA 監管健康保險公司的網路風險評估與事件應變計畫：借鏡 2022 年資料外洩事件

<br/>

---------

<h2>Outline｜專題簡介</h2>

Could a response plan built on Australian regulatory requirements have stopped a breach like Medibank's? This project explores that question: every response time and tolerance level is tied to a regulation or a stated assumption, and the plan is worked through against the sequence of the real breach.

一份依澳洲法規要求建立的應變計畫，能否阻止像 Medibank 這樣的外洩事件？本專題即在探討這個問題：每個回應時間與容忍度都對應到法規或明確的假設，並對照真實外洩事件的攻擊順序逐步推演。

This project assesses risk and develops a response plan for Coralbay Health, a fictional APRA-regulated Australian private health insurer that holds member health and claims data and relies on third-party IT service providers and a managed security provider. Using a fictional organisation allows the plan to define internal details such as roles, risk owners and control status without describing any real company.

本專題為 Coralbay Health 進行風險評估並制定應變計畫。Coralbay Health 是一家虛構、受 APRA 監管的澳洲私人健康保險公司，持有會員健康與理賠資料，並仰賴第三方 IT 服務商與委外資安服務商。採用虛構組織，使計畫能自由設定角色、風險負責人與控制狀態等內部細節，而不涉及任何真實公司的內部狀況。

The plan is informed by a real case: the data breach Medibank disclosed in October 2022, which exposed the personal and health information of about 9.7 million current and former customers. After Medibank refused to pay a ransom, stolen records were published on the dark web between November and December 2022.

本計畫以真實個案作為參考：Medibank 於 2022 年 10 月揭露的資料外洩事件，約 970 萬名現有與前客戶的個人與健康資訊遭外洩。在 Medibank 拒絕支付贖金後，遭竊紀錄於 2022 年 11 月至 12 月間陸續在暗網公開。

According to the concise statement filed by the Australian Information Commissioner, a third-party IT worker's credentials were stolen by malware, the VPN did not require multi-factor authentication, and security alerts were not appropriately triaged or escalated. These are allegations before the Federal Court, which had not made findings at the time of writing. This portfolio is based on public sources and is not affiliated with Medibank.

依據澳洲資訊專員提出的起訴摘要，第三方 IT 人員的憑證遭惡意程式竊取，VPN 未要求多重要素驗證，且資安告警未被適當分級或升級。上述內容為聯邦法院審理中的指控，截至撰寫時法院尚未做出認定。本作品集依據公開資料撰寫，與 Medibank 無任何關係。

The plan is structured on the ISO/IEC 27035-1:2023 incident management phases and tested with a "what if" tabletop exercise: if Coralbay faced the same sequence of attacker actions, could its plan contain the incident before data was extracted at scale? The exercise runs a main branch, where the plan works as designed, and a contingency branch, where containment fails, so that every part of the plan is tested. The plan itself is published as a separate document, [IR-Plan.md](IR-Plan.md); the exercise and its results are recorded in a workbook and an incident report.

本計畫以 ISO/IEC 27035-1:2023 的事件管理階段為架構，並以 what if 桌上演練進行測試：若 Coralbay 面對相同的攻擊順序，計畫能否在資料遭大規模竊取之前完成圍堵？演練分為兩條分支：主分支依計畫順利運作，應變分支則假設圍堵失敗，讓計畫的每個部分都經過測試。計畫本身另以獨立文件 [IR-Plan.md](IR-Plan.md) 發布；演練過程與結果則記錄於試算表與事件報告。

<br/>

---------

<h2>Key Learning Outcomes｜主要學習成果</h2>

* Structure an incident response plan on the ISO/IEC 27035-1 phases and cross-reference NIST SP 800-61 Rev. 3<br/>
依 ISO/IEC 27035-1 階段架構事件應變計畫，並對照 NIST SP 800-61 Rev. 3

* Define severity levels with response times, and state the basis for every time and score<br/>
定義嚴重度分級與回應時間，並說明每個時間與分數的依據

* Build SOCI Act, APRA CPS 234, APRA CPS 230 and Notifiable Data Breaches deadlines into the response<br/>
將 SOCI 法、APRA CPS 234、APRA CPS 230 與資料外洩通報 (NDB) 的時限納入應變流程

* Apply APRA CPS 230 to define critical operations, tolerance levels and material service providers<br/>
依 APRA CPS 230 定義關鍵營運、容忍度與重大服務提供者

* Map plan risks to the Essential Eight and identify where a target maturity level still leaves a gap<br/>
將計畫風險對應至 Essential Eight，並找出目標成熟度等級下仍存在的缺口

* Assign incident responsibilities with a RACI matrix, including third-party IT providers<br/>
以 RACI 矩陣分配事件權責，並納入第三方 IT 服務商

* Define who is told what, when and by whom in a communication matrix, using out-of-band channels during a P1<br/>
以溝通矩陣界定由誰在何時向誰傳達什麼，並於 P1 事件期間使用帶外管道

* Design a tabletop exercise from a real breach and test both the success and failure paths of a plan<br/>
以真實外洩事件設計桌上演練，並同時測試計畫的成功與失敗路徑

* Record identification, response and communication for each exercise inject<br/>
記錄每個演練事件的識別、回應與溝通

* Summarise results in an incident report with a timeline chart and prioritised remediation<br/>
以含時間軸圖與優先修補行動的事件報告彙整結果

* Distinguish alleged facts from findings when using court and regulator sources<br/>
引用法院與主管機關資料時，區分指控與已認定的事實

<br/>

---------

<h2>Tools and Concepts Covered｜涵蓋工具與概念</h2>

| Category (分類)                                      | Tools / Concepts (工具 / 概念)       |
| ------------------------------------------------ | ------------------------------ |
| Plan Documentation <br/>計畫文件                    | Markdown, Microsoft Excel, Microsoft Word <br/>Markdown、試算表軟體、文書處理軟體 |
| Incident Management Standard <br/>事件管理標準       | ISO/IEC 27035-1:2023 <br/>ISO/IEC 27035-1:2023 資訊安全事件管理 |
| Incident Response Framework <br/>事件應變框架        | NIST SP 800-61 Rev. 3, NIST CSF 2.0 <br/>NIST 事件應變指引第 3 版、NIST 網路安全框架 2.0 |
| Severity and Escalation <br/>嚴重度與升級            | P1-P4 Severity Levels, Escalation Matrix <br/>P1-P4 嚴重度分級、升級矩陣 |
| Roles and Responsibilities <br/>角色與權責           | RACI Matrix <br/>RACI 權責矩陣 |
| Communications <br/>溝通                             | Communication Matrix, Out-of-Band Channel <br/>溝通矩陣、帶外溝通管道 |
| Regulatory Notification <br/>主管機關通報            | SOCI Act 2018 (Part 2B), Cyber Security Act 2024 (Part 3), APRA CPS 234, APRA CPS 230, Privacy Act 1988 (NDB Scheme) <br/>2018 年關鍵基礎設施安全法 (第 2B 部)、2024 年網路安全法 (第 3 部)、APRA CPS 234、APRA CPS 230、1988 年隱私法 (NDB 通報機制) |
| Operational Resilience <br/>營運韌性                 | CPS 230, CPG 230, Critical Operations, Tolerance Levels, Material Service Providers <br/>CPS 230、CPG 230、關鍵營運、容忍度、重大服務提供者 |
| Baseline Controls <br/>基準控制                    | ASD Essential Eight Maturity Model, ASD Essentials <br/>ASD Essential Eight 成熟度模型、ASD Essentials |
| Exercise Design <br/>演練設計                        | Tabletop Exercise, Injects, Main and Contingency Branches, Scoring and Debrief <br/>桌上演練、演練事件、主分支與應變分支、評分與檢討 |
| Incident Reporting <br/>事件報告                     | Incident Report Template, Response Metrics, Timeline Chart <br/>事件報告範本、回應時間指標、時間軸圖 |
| Risk Assessment <br/>風險評估                        | 5×5 Likelihood × Impact, Rating Basis, Residual Risk <br/>5×5 可能性 × 衝擊、評分依據、殘餘風險 |
| Third-Party Risk <br/>第三方風險                     | Privileged Access Management, Out-of-Band Verification <br/>特權存取管理、帶外查證 |
| Identity Security <br/>身分安全                      | Phishing-Resistant MFA, Conditional Access <br/>抗釣魚 MFA、條件式存取 |
| Security Monitoring <br/>資安監控                    | EDR, SIEM Triage Times, Egress and DLP Alerts <br/>端點偵測與回應 (EDR)、SIEM 分級時限、外傳與 DLP 告警 |
| Extortion Response <br/>勒索應變                     | Ransom Policy, Law Enforcement Engagement <br/>贖金政策、執法機關聯繫 |

<br/>

---------

<h2>Materials and Methods｜材料與方法</h2>

[Environment]

* Markdown, Microsoft Excel and Microsoft Word<br/>
Markdown、試算表軟體與文書處理軟體

* ISO/IEC 27035-1:2023, NIST SP 800-61 Rev. 3 and NIST CSF 2.0<br/>
ISO/IEC 27035-1:2023、NIST 事件應變指引與網路安全框架

* SOCI Act, Cyber Security Act 2024, APRA CPS 234, CPS 230 and CPG 230, and OAIC Notifiable Data Breaches guidance<br/>
關鍵基礎設施安全法、網路安全法、APRA CPS 234、CPS 230 與 CPG 230，以及 OAIC 資料外洩通報指引

* OAIC concise statement and alleged timeline for the Medibank breach<br/>
OAIC 就 Medibank 事件提出的起訴摘要與指控時間軸

* ASD Essential Eight maturity model and APRA's letter on common cyber resilience weaknesses<br/>
ASD Essential Eight 成熟度模型與 APRA 關於常見網路韌性弱點的致業界函

[Tasks]

* Write the Incident Response Plan<br/>
撰寫事件應變計畫

* Assess Complex Risks to the Plan, with the Basis for Each Rating, and Map Them to the Essential Eight<br/>
評估計畫面臨的複雜風險，說明每項評分的依據，並對應至 Essential Eight

* Run a What-If Tabletop Exercise with Main and Contingency Branches<br/>
執行含主分支與應變分支的 what if 桌上演練

* Report the Results: Incident Report, Response Metrics and Remediation<br/>
報告結果：事件報告、回應時間指標與修補行動

* Compare Timelines and Score the Exercise<br/>
比較時間軸並為演練評分

<br/>

---------

<h2>Practice｜實踐</h2>

<p align="center">
<b>Task 1-1: Incident Response Plan<br/> (事件應變計畫)</b><br/>
<a href="IR-Plan.md">IR-Plan.md</a>
<br />
* Wrote the plan as a single document in the order the response is carried out: purpose, scope, severity levels, roles, <br/>communications, detection, assessment, containment, eradication, recovery, notification and lessons learned.<br/>
將計畫寫成單一文件，依應變執行順序排列：目的、範圍、嚴重度分級、角色、溝通、偵測、評估、<br/>圍堵、根除、復原、通報與經驗教訓<br/>
<br />
* Set the objective as containing a P1 incident before data can be extracted at scale, and defined four severity levels <br/>whose response times are labelled as assumptions with their derivation.<br/>
將目標定為在資料遭大規模竊取前完成 P1 事件的圍堵，並定義四個嚴重度等級，<br/>其回應時間皆標示為假設並附推算方式<br/>
<br />
* Required evidence that each containment action took effect, set acceptance criteria for recovery, <br/>and added a communication matrix and a closure checklist.<br/>
要求每項圍堵行動都要有已生效的證據，訂定復原驗收條件，並加入溝通矩陣與結案檢查表<br/>
<br />
<br />
<b>Task 1-2: Operational Resilience under CPS 230<br/> (CPS 230 營運韌性)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Operational Resilience under CPS 230"/>
<br />
* Defined three critical operations with tolerance levels for maximum disruption, maximum data loss and minimum service, <br/>each labelled as an assumption with its derivation.<br/>
定義三項關鍵營運，並為最長中斷時間、最大資料損失與最低服務水準設定容忍度，<br/>每項皆標示為假設並附推算方式<br/>
<br />
* Registered the third-party IT provider and managed security provider as material service providers, <br/>and used the Code Spaces breach from GRC101 to assess whether critical operations survive a provider failing within a day.<br/>
將第三方 IT 服務商與委外資安服務商列為重大服務提供者，<br/>並以 GRC101 的 Code Spaces 事件評估服務商在一天內失效時，關鍵營運能否維持<br/>
<br />
<br />
<b>Task 2-1: Complex Risks and Rating Basis<br/> (複雜風險與評分依據)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Complex Risks and Rating Basis"/>
<br />
* Identified seven risks that could cause the plan to fail, including a material service provider failure added for CPS 230, <br/>and recorded the basis for every score, separating Coralbay's assumed control status from evidence alleged in the case reference.<br/>
識別可能導致計畫失效的七項風險，包括因應 CPS 230 新增的重大服務提供者失效，並為每個分數記錄依據，<br/>區分 Coralbay 的假設控制狀態與個案參考中的指控證據<br/>
<br />
* Scored likelihood and impact on 1-5 scales (High 15-25, Medium 8-14, Low 1-7); <br/>remote access without MFA scored highest at 25.<br/>
可能性與衝擊皆採 1-5 等級評分 (高 15-25、中 8-14、低 1-7)；<br/>無需 MFA 即可遠端存取的風險分數最高，達 25 分<br/>
<br />
<br />
<b>Task 2-2: Solutions and Residual Risk<br/> (解決方案與殘餘風險)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Solutions and Residual Risk"/>
<br />
* Assigned a solution and owner to each risk and explained why each residual score changed or did not; <br/>no risk remains High; extortion stays Medium because it depends on extraction succeeding, <br/>and provider failure stays Medium because Coralbay cannot control whether a provider fails.<br/>
為每項風險指定解決方案與負責人，並說明殘餘分數變動或不變的原因；已無高風險項目，<br/>勒索維持中風險，因其取決於竊取是否成功；服務商失效維持中風險，因 Coralbay 無法控制服務商是否失效<br/>
<br />
<br />
<b>Task 2-3: Essential Eight Mapping<br/> (Essential Eight 對照)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Essential Eight Mapping"/>
<br />
* Mapped the seven risks to the Essential Eight against an assumed target of Maturity Level Two; three strategies are not met <br/>under the scenario settings, and P-03 to P-06 fall outside the model, which covers prevention rather than detection or response.<br/>
以假設的目標成熟度等級二 (ML2) 將七項風險對應至 Essential Eight；在情境設定下有三項策略未達標，<br/>P-03 至 P-06 則不在模型範圍內，因為模型涵蓋的是預防，而非偵測與應變<br/>
<br />
* Found that even at the target level, application control is not required on internal servers until Maturity Level Three, <br/>so the credential-dumping tool at M-3 would still run; owned EDR alerts remain the control that catches it.<br/>
發現即使達到目標等級，內部伺服器的應用程式控制要到 ML3 才要求，<br/>因此 M-3 的憑證傾印工具仍可執行；有人負責的 EDR 告警仍是攔截它的控制<br/>
<br />
<br />
<b>Task 3-1: Tabletop Exercise, Main Branch<br/> (桌上演練：主分支)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Tabletop Exercise Main Branch"/>
<br />
* Turned the alleged attack sequence into six injects for Coralbay, timed from T0, the first VPN logon, <br/>and recorded how each inject is identified, responded to and communicated under the plan.<br/>
將被指控的攻擊順序轉化為 Coralbay 的六個演練事件，以 T0 (首次登入 VPN) 為時間基準，<br/>並記錄每個演練事件在計畫下如何識別、回應與溝通<br/>
<br />
* Found two break points: a risky sign-in at T-11, missed in the exercise because the provider's confirmation <br/>was not checked, and EDR alerts at T+1, where containment within 4 hours removed the attacker before bulk extraction.<br/>
找出兩個中斷點：T-11 的高風險登入，因服務商的確認未經查證而在演練中錯失；<br/>以及 T+1 的 EDR 告警，4 小時內完成圍堵，在大量竊取前移除攻擊者<br/>
<br />
<br />
<b>Task 3-2: Tabletop Exercise, Contingency Branch<br/> (桌上演練：應變分支)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Tabletop Exercise Contingency Branch"/>
<br />
* Assumed the T+1 alerts were missed, as alleged in the case reference, to test the notification, <br/>extortion and member support steps that the main branch never reached.<br/>
假設 T+1 的告警遭遺漏 (與個案參考的指控相同)，以測試主分支未觸及的通報、勒索應變與會員支援步驟<br/>
<br />
* The plan met the ACSC, APRA and NDB deadlines from the point of detection, but could only reduce harm: <br/>publication of member data could not be prevented once extraction had succeeded.<br/>
計畫自偵測起符合 ACSC、APRA 與 NDB 期限，但只能減輕損害：<br/>資料一旦遭竊取成功，就無法阻止會員資料公開<br/>
<br />
<br />
<b>Task 4-1: Incident Report<br/> (事件報告)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Incident Report"/>
<br />
* Summarised the main branch in an incident report, marking each entry as an exercise fact, <br/>an exercise assumption or unknown, followed by the incident timeline.<br/>
以事件報告彙整主分支，並將每個欄位標示為演練事實、演練假設或未知，之後附上事件時間軸<br/>
<br />
* Produced the same report as a Word document with a timeline chart and a sign-off section.<br/>
另以 Word 文件製作同一份報告，並加入時間軸圖與簽核欄<br/>
<br />
<br />
<b>Task 4-2: Response Metrics<br/> (回應時間指標)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Response Metrics"/>
<br />
* Measured each stage of the response against its target; every target in the main branch was met, <br/>but 12 days passed between the earliest indicator and the declaration.<br/>
以目標檢視應變的每個階段；主分支的所有目標皆符合，<br/>但從最早跡象到宣告事件之間相隔 12 天<br/>
<br />
<br />
<b>Task 4-3: Remediation Actions<br/> (修補行動)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Remediation Actions"/>
<br />
* Turned the exercise findings into six remediation actions, each linked to a risk, an owner and a priority, <br/>with the reason for each priority recorded.<br/>
將演練發現轉化為六項修補行動，每項皆連結風險、負責人與優先順序，並記錄排序理由<br/>
<br />
<br />
<b>Task 5: Response Timeline Chart<br/> (應變時間軸圖)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Response Timeline Chart"/>
<br />
* Compared the alleged case timeline (red) with Coralbay's main-branch response (blue) and the regulatory windows (yellow), <br/>measured in days from T0.<br/>
以 T0 起算的天數，比較指控的個案時間軸 (紅色)、Coralbay 主分支的應變 (藍色) 與法定期限 (黃色)<br/>
<br />
* In the case reference, access went undetected for about seven weeks (alleged); <br/>under Coralbay's plan, access ended on the day of the first EDR alert.<br/>
個案參考中，存取約七週未被察覺 (指控)；<br/>在 Coralbay 的計畫下，存取於首次 EDR 告警當天即告終止<br/>
<br />
<br />
<b>Task 6-1: Exercise Scoring<br/> (演練評分)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Exercise Scoring"/>
<br />
* Scored both branches from 0 to 2 on five dimensions, with the basis for each score; <br/>the main branch scored 9 of 10 and the contingency branch 7 of 10.<br/>
以五個面向為兩條分支各給 0 至 2 分，並附評分依據；<br/>主分支得 9 分 (滿分 10)，應變分支得 7 分<br/>
<br />
<br />
<b>Task 6-2: Exercise Debrief<br/> (演練檢討)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Exercise Debrief"/>
<br />
* Answered four debrief questions: which assumption failed first, what evidence changed the decision, <br/>what the team could not observe and which single action most reduces recurrence.<br/>
回答四個檢討問題：最先失效的假設、改變決策的證據、團隊無法觀察到的部分，<br/>以及最能防止再次發生的單一行動<br/>
<br />
<br />
</p>

---------

<h2>Results｜專題結論</h2>

This project produced an incident response plan for Coralbay Health covering purpose, severity levels, response phases, roles and seven complex risks, and tested it with a two-branch tabletop exercise built from the public timeline of the Medibank breach. Every response time and risk score is labelled with its basis, so that regulatory deadlines, case evidence and assumptions can be told apart.

本專題為 Coralbay Health 制定事件應變計畫，涵蓋目的、嚴重度分級、應變階段、角色與七項複雜風險，並以 Medibank 外洩事件的公開時間軸設計兩條分支的桌上演練加以測試。每個回應時間與風險分數都標示了依據，可清楚區分法定期限、個案證據與假設。

In the main branch, the plan contained the incident on the day of the first EDR alert, before bulk extraction began. This depended on alerts reaching a staffed queue with a one-hour triage target. The earlier opportunity at T-11 was missed because a provider's confirmation was accepted without independent checking, which became one of the two immediate remediation actions alongside phishing-resistant MFA.

在主分支中，計畫於首次 EDR 告警當天、大量竊取開始之前完成圍堵。這取決於告警送進有人值班、1 小時內分級的佇列。T-11 的更早機會之所以錯失，是因為服務商的確認未經獨立查證就被接受；這項發現與抗釣魚 MFA 並列為兩項立即執行的修補行動。

The contingency branch showed the limits of any response plan. Once data had been extracted, the plan could still meet the ACSC, APRA and NDB deadlines and handle the extortion demand under an agreed policy, but it could not prevent publication. For Coralbay, the controls that matter most are the ones that act before extraction: MFA, owned alerts and egress monitoring.

應變分支則顯示了任何應變計畫的極限。資料一旦遭竊取，計畫仍能符合 ACSC、APRA 與 NDB 期限，並依既定政策處理勒索要求，但無法阻止資料公開。對 Coralbay 而言，最關鍵的是在竊取發生前發揮作用的控制：MFA、有人負責的告警，以及外傳監控。

The CPS 230 assessment found the same weak point as GRC101: all three critical operations depend on one IT provider. The data systems' 12-hour tolerance can only be met if backups sit outside that provider's reach, so provider failure is recorded as a Medium residual risk (P-07) with a named owner, and a provider-failure branch is planned for the next exercise.

CPS 230 評估發現與 GRC101 相同的弱點：三項關鍵營運全部仰賴單一 IT 服務商。資料系統 12 小時的容忍度，只有在備份位於該服務商無法觸及之處時才能達成；因此服務商失效列為中度殘餘風險 (P-07) 並指定負責人，服務商失效分支則排入下一次演練。

Mapping the risks to the Essential Eight showed that a maturity target does not replace scenario testing. At the assumed Maturity Level Two, application control would still not cover the internal server used in the attack, so the plan's detection and response steps remain necessary even with the baseline in place.

將風險對應至 Essential Eight 後發現，成熟度目標無法取代情境測試。在假設的 ML2 下，應用程式控制仍不涵蓋攻擊中使用的內部伺服器，因此即使基準控制到位，計畫中的偵測與應變步驟仍不可或缺。

<br />
<br />

---------

<h2>Security Insight｜安全洞察</h2>

A response plan is tested by its failure paths as much as its success path. If the exercise had stopped once containment worked, the notification, extortion and member support steps would never have been checked. Running a contingency branch is what showed that those steps meet their deadlines but cannot undo a completed extraction.

應變計畫不只要測試成功路徑，也要測試失敗路徑。若演練在圍堵成功後就停止，通報、勒索應變與會員支援步驟都不會被檢驗到。正是應變分支顯示這些步驟雖能符合期限，卻無法挽回已完成的竊取。

Response times need a stated basis. Only the notification deadlines in this plan come from regulation; triage and containment times are choices that Coralbay makes, so the plan records how each was derived. An unexplained number in a plan cannot be defended to a regulator or auditor, and cannot be adjusted sensibly when circumstances change.

回應時間必須寫明依據。本計畫中只有通報期限來自法規，分級與圍堵時間都是 Coralbay 自行訂定的選擇，因此計畫記錄了每個時間的推算方式。計畫中沒有說明來源的數字，既無法向主管機關或稽核員說明，也無法在情況改變時合理調整。

Third-party access is part of an organisation's own attack surface. In the exercise, the earliest chance to stop the intrusion depended on how a provider's answer was verified. Requirements for third-party administrators, such as managed devices, MFA, just-in-time privilege ([SC305](https://github.com/AlmostNeverDone/SC305)) and out-of-band verification, need to be enforced by technical controls as well as written into contracts. Data-layer controls such as encryption and masking must pass the same test: can someone holding a privileged account get around them? In this case they cannot stop an attacker with top privilege, so they reduce what can be used, not whether data can be taken.

第三方存取屬於組織本身攻擊面的一部分。在演練中，阻止入侵的最早機會取決於如何查證服務商的回覆。對第三方管理員的要求，例如受管理裝置、MFA、即時特權 (SC305) 與帶外查證，除了寫入合約，也必須以技術控制強制執行。加密與遮罩等資料層控制也必須通過同一個檢驗：持有特權帳號的人能否繞過？在本案中，這些控制擋不住取得最高權限的攻擊者，因此它們降低的是遭竊資料的可用性，而不是資料能否被拿走。

The consequences of a breach continue long after recovery. Following the incident, APRA raised Medibank's capital requirement by $250 million and the OAIC began civil penalty proceedings. An incident response plan therefore needs to cover regulator engagement and evidence handling as well as the technical response.

外洩事件的後果在系統復原後仍會持續。事件發生後，APRA 將 Medibank 的資本要求提高 2.5 億澳元，OAIC 也提起民事罰款訴訟。因此，事件應變計畫除了技術應變，也必須涵蓋與主管機關的溝通及證據處理。

Incident response and operational resilience answer different questions. Notification deadlines measure how quickly Coralbay tells regulators; tolerance levels measure how long members can go without service. A plan can meet every deadline and still leave members unable to claim, so the two need to be planned and tested together.

事件應變與營運韌性回答的是不同問題。通報期限衡量 Coralbay 多快告知主管機關，容忍度衡量會員可以多久沒有服務。一份計畫可能符合所有期限，卻仍讓會員無法理賠，因此兩者必須一併規劃與測試。

<br />
<br />

---------

<h2>Reference｜參考</h2>

* [UniSQ] [CIS6707 Cyber Incident Management and Response](https://handbook-guide.unisq.edu.au/course/2025/CIS6707?year=2025)<br/>
* [ISO] [ISO/IEC 27035-1:2023 Information security incident management, Part 1: Principles and process](https://www.iso.org/standard/78973.html)<br/>
* [OAIC] [Medibank data breach: alleged timeline](https://www.oaic.gov.au/__data/assets/pdf_file/0037/228979/Medibank-data-breach-alleged-timeline-infographic.pdf)<br/>
* [OAIC] [Australian Information Commissioner v Medibank Private Limited, concise statement](https://www.oaic.gov.au/__data/assets/pdf_file/0025/221974/Australian-Information-Commissioner-v-Medibank-Private-Limited-concise-statement.pdf)<br/>
* [APRA] [APRA takes action against Medibank Private in relation to cyber incident](https://www.apra.gov.au/news-and-publications/apra-takes-action-against-medibank-private-relation-cyber-incident)<br/>
* [APRA] [Prudential Standard CPS 234 Information Security](https://www.apra.gov.au/standards/cps-234)<br/>
* [APRA] [Prudential Standard CPS 230 Operational Risk Management](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf)<br/>
* [APRA] [Prudential Practice Guide CPG 230 Operational Risk Management](https://www.apra.gov.au/system/files/2026-05/Prudential%20Practice%20Guide%20CPG%20230%20-%20Operational%20Risk%20Management%20-%20clean.pdf)<br/>
* [APRA] [Additional insights on common cyber resilience weaknesses](https://www.apra.gov.au/additional-insights-on-common-cyber-resilience-weaknesses)<br/>
* [ASD] [Essential Eight maturity model](https://www.cyber.gov.au/publication/essential-eight-maturity-model)<br/>
* [ASD] [ASD Essentials: evolving our approach to cyber security resilience](https://www.cyber.gov.au/news/asd-essentials-evolving-our-approach-to-cyber-security-resilience)<br/>
* [Federal Register of Legislation] [Security of Critical Infrastructure Act 2018](https://www.legislation.gov.au/C2018A00029/latest/text)<br/>
* [Federal Register of Legislation] [Cyber Security Act 2024](https://www.legislation.gov.au/C2024A00098/latest/text)<br/>
* [OAIC] [Quick reference guide for responding to data breaches](https://www.oaic.gov.au/privacy/notifiable-data-breaches/quick-reference-guide-for-responding-to-data-breaches)<br/>
* [NIST] [SP 800-61 Rev. 3, Incident Response Recommendations and Considerations for Cybersecurity Risk Management](https://csrc.nist.gov/pubs/sp/800/61/r3/final)<br/>
* [NIST] [The NIST Cybersecurity Framework (CSF) 2.0](https://doi.org/10.6028/NIST.CSWP.29)<br/>
* [Related Project] [GRC101 Post-Incident Cloud Risk Register: Lessons Learned from the Code Spaces Breach](https://github.com/AlmostNeverDone/GRC101)<br/>
* [Related Project] [SC305 Microsoft Entra ID Privileged Access Governance: PIM, Just-in-Time Access, and Access Reviews](https://github.com/AlmostNeverDone/SC305)<br/>
<br/>

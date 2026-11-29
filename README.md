# Cyber Incident Response Plan and Incident Replay: <br/>Medibank 2022 Data Breach Case Study

網路事件應變計畫與事件回放：2022 年 Medibank 資料外洩事件個案研究

<br/>

---------

<h2>Outline｜專題簡介</h2>

In October 2022, Medibank, one of Australia's largest private health insurers, disclosed a cyber attack that exposed the personal and health information of about 9.7 million current and former customers across its Medibank, ahm and international student policies. The attacker demanded a ransom, and after Medibank refused to pay, stolen records were published on the dark web between November and December 2022.

2022 年 10 月，澳洲最大的私人健康保險公司之一 Medibank 揭露一起網路攻擊，約 970 萬名現有與前客戶的個人與健康資訊遭外洩，範圍涵蓋 Medibank、ahm 與國際學生保單。攻擊者要求贖金，在 Medibank 拒絕付款後，遭竊紀錄於 2022 年 11 月至 12 月間陸續在暗網公開。

According to the Australian Information Commissioner's civil penalty proceedings, credentials belonging to a third-party IT worker were stolen by malware, the VPN did not require multi-factor authentication, and security alerts were not triaged or escalated while about 520GB of data was extracted over several weeks. These are allegations before the Federal Court, which had not made findings at the time of writing.

依據澳洲資訊專員提起的民事罰款訴訟，第三方 IT 人員的憑證遭惡意程式竊取，VPN 未要求多重要素驗證，且在約 520GB 資料於數週內遭竊取期間，資安告警未被分級或升級。上述內容為聯邦法院審理中的指控，截至撰寫時法院尚未做出認定。

This project uses the breach as a case study to build an incident response plan for a health insurer. The plan covers response phases mapped to NIST CSF 2.0, a RACI matrix for seven roles and six complex risks revealed by the breach. The public timeline of the breach is then replayed against the plan to show where each requirement would have changed the outcome.

本專題以此事件為個案，為健康保險公司建立事件應變計畫，內容包括對應 NIST CSF 2.0 的應變階段、七個角色的 RACI 權責矩陣，以及事件揭露的六項複雜風險。接著以本計畫回放事件的公開時間軸，說明每項要求可能如何改變事件結果。

<br/>

---------

<h2>Key Learning Outcomes｜主要學習成果</h2>

* Analyse a real Australian data breach using regulator filings and public records<br/>
運用主管機關文件與公開紀錄分析澳洲真實資料外洩事件

* Structure an incident response plan by phase and map each phase to NIST CSF 2.0 functions<br/>
依階段架構事件應變計畫，並將各階段對應至 NIST CSF 2.0 功能

* Assign incident responsibilities with a RACI matrix, including third-party IT providers<br/>
以 RACI 矩陣分配事件權責，並納入第三方 IT 服務商

* Build APRA CPS 234 and Notifiable Data Breaches deadlines into the response<br/>
將 APRA CPS 234 與資料外洩通報機制 (NDB) 的時限納入應變流程

* Translate root causes of a breach into scored risks with owners and solutions<br/>
將外洩事件的根本原因轉化為具評分、負責人與解決方案的風險項目

* Replay a real incident timeline against a plan to identify control gaps<br/>
以應變計畫回放真實事件時間軸，找出控制缺口

* Prioritise remediation actions from lessons learned<br/>
依經驗教訓排定改善行動的優先順序

* Distinguish alleged facts from findings when using court and regulator sources<br/>
引用法院與主管機關資料時，區分指控與已認定的事實

<br/>

---------

<h2>Tools and Concepts Covered｜涵蓋工具與概念</h2>

| Category (分類)                                      | Tools / Concepts (工具 / 概念)       |
| ------------------------------------------------ | ------------------------------ |
| Plan Documentation <br/>計畫文件                    | Microsoft Excel <br/>試算表軟體 |
| Incident Response Framework <br/>事件應變框架        | NIST SP 800-61 Rev. 3, NIST CSF 2.0 <br/>NIST 事件應變指引第 3 版、NIST 網路安全框架 2.0 |
| Response Lifecycle <br/>應變生命週期                 | Preparation, Detection & Analysis, Containment, Eradication, Recovery, Post-Incident Review <br/>準備、偵測與分析、圍堵、根除、復原、事後檢討 |
| Roles and Responsibilities <br/>角色與權責           | RACI Matrix <br/>RACI 權責矩陣 |
| Regulatory Notification <br/>主管機關通報            | APRA CPS 234, Privacy Act 1988 (NDB Scheme) <br/>APRA CPS 234、1988 年隱私法 (NDB 通報機制) |
| Case Analysis <br/>個案分析                          | OAIC Concise Statement, Incident Replay <br/>OAIC 起訴摘要、事件回放 |
| Risk Assessment <br/>風險評估                        | 5×5 Likelihood × Impact, Inherent and Residual Risk <br/>5×5 可能性 × 衝擊、固有與殘餘風險 |
| Third-Party Risk <br/>第三方風險                     | Privileged Access Management, Just-in-Time Access <br/>特權存取管理、即時存取 |
| Identity Security <br/>身分安全                      | Phishing-Resistant MFA, Conditional Access <br/>抗釣魚 MFA、條件式存取 |
| Security Monitoring <br/>資安監控                    | EDR, SIEM Triage SLAs, Escalation Matrix <br/>端點偵測與回應 (EDR)、SIEM 分級時限、升級矩陣 |
| Data Protection <br/>資料保護                        | DLP, Egress Monitoring, Data Retention <br/>資料外洩防護 (DLP)、外傳監控、資料保存 |
| Extortion Response <br/>勒索應變                     | Ransom Policy, Law Enforcement Engagement <br/>贖金政策、執法機關聯繫 |

<br/>

---------

<h2>Materials and Methods｜材料與方法</h2>

[Environment]

* Microsoft Excel<br/>
試算表軟體

* NIST SP 800-61 Rev. 3 and NIST CSF 2.0<br/>
NIST 事件應變指引與網路安全框架

* APRA CPS 234 and OAIC Notifiable Data Breaches guidance<br/>
APRA 資訊安全標準與 OAIC 資料外洩通報指引

* OAIC concise statement and alleged timeline for the Medibank breach<br/>
OAIC 就 Medibank 事件提出的起訴摘要與指控時間軸

[Tasks]

* Define Response Phases and Key Activities<br/>
定義應變階段與關鍵活動

* Assign Roles and Responsibilities<br/>
分配角色與權責

* Assess Complex Risks Revealed by the Breach<br/>
評估事件揭露的複雜風險

* Replay the Incident Against the Plan<br/>
以應變計畫回放事件

* Prioritise Lessons Learned and Remediation<br/>
排定經驗教訓與改善行動優先順序

<br/>

---------

<h2>Practice｜實踐</h2>

<p align="center">
<b>Task 1: Response Phases and Key Activities<br/> (應變階段與關鍵活動)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Response Phases and Key Activities"/>
<br />
* Defined seven response phases, each mapped to a NIST CSF 2.0 function, with a lead role, <br/>expected evidence and a target time.<br/>
定義七個應變階段，每個階段皆對應一項 NIST CSF 2.0 功能，並設定主導角色、應留存的證據與目標時間<br/>
<br />
* Built the breach's alleged weaknesses into the plan, including MFA for third-party access <br/>and alerts routed to a staffed queue instead of a mailbox.<br/>
將事件中被指控的弱點納入計畫，包括第三方存取須使用 MFA，以及告警須送入有專人處理的佇列而非信箱<br/>
<br />
<br />
<b>Task 2: Roles and Responsibilities<br/> (角色與權責)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Roles and Responsibilities RACI"/>
<br />
* Built a RACI matrix for seven roles across seven key activities, adding a Third-Party Manager <br/>responsible for revoking provider access during containment.<br/>
為七個角色建立涵蓋七項關鍵活動的 RACI 矩陣，並新增第三方管理窗口，負責在圍堵階段撤銷服務商存取權<br/>
<br />
* Placed accountability for regulator notification and the extortion decision with the CEO, <br/>with one accountable role per activity.<br/>
主管機關通報與勒索決策的最終責任由執行長承擔，並確保每項活動僅有一位最終負責角色<br/>
<br />
<br />
<b>Task 3: Complex Risks Revealed by the Breach<br/> (事件揭露的複雜風險)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Complex Risks Revealed by the Breach"/>
<br />
* Translated six weaknesses from the breach into scored risks, from compromised third-party <br/>credentials to regulatory and legal consequences.<br/>
將事件中的六項弱點轉化為已評分的風險，涵蓋第三方憑證遭竊到監管與法律後果<br/>
<br />
* Rated remote access without MFA as the highest risk at 25; with the planned solutions, <br/>no risk remains High.<br/>
無需 MFA 即可遠端存取的風險評分最高，達 25 分；規劃的解決方案落實後，已無高風險項目<br/>
<br />
<br />
<b>Task 4-1: Incident Replay, Initial Access to Detection<br/> (事件回放：初始存取至偵測)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Incident Replay Initial Access to Detection"/>
<br />
* Replayed the OAIC's alleged timeline from August to October 2022 against the plan, <br/>linking each missed control to a risk in the register.<br/>
以本計畫回放 OAIC 指控的 2022 年 8 月至 10 月時間軸，並將每項未發揮作用的控制連結至風險登錄表<br/>
<br />
* Showed that the alleged gaps in MFA, alert triage and egress monitoring allowed <br/>about seven weeks to pass between initial access and detection.<br/>
說明 MFA、告警分級與外傳監控方面被指控的缺口，使初始存取到偵測之間相隔約七週<br/>
<br />
<br />
<b>Task 4-2: Incident Replay, Extortion to Regulatory Action<br/> (事件回放：勒索至監管行動)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Incident Replay Extortion to Regulatory Action"/>
<br />
* Compared the extortion, notification and publication stages with the plan's requirements, <br/>finding that the OAIC notification fell within the NDB assessment period.<br/>
將勒索、通報與資料公開階段與計畫要求比較，確認向 OAIC 的通報落在 NDB 評估期限內<br/>
<br />
<br />
<b>Task 5: Lessons Learned and Remediation Priorities<br/> (經驗教訓與改善優先順序)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Lessons Learned and Remediation Priorities"/>
<br />
* Recorded five lessons from the breach, each with a remediation action, owner and priority, <br/>and linked them back to the risk register.<br/>
記錄事件的五項經驗教訓，每項皆有改善行動、負責人與優先順序，並連結回風險登錄表<br/>
<br />
<br />
</p>

---------

<h2>Results｜專題結論</h2>

This project produced an incident response plan for a health insurer, built around the weaknesses alleged in the 2022 Medibank breach. The plan covers response phases, roles, regulatory notification and six complex risks, and it was tested by replaying the breach's public timeline.

本專題以 2022 年 Medibank 外洩事件中被指控的弱點為核心，為健康保險公司建立事件應變計畫。計畫涵蓋應變階段、角色、主管機關通報與六項複雜風險，並透過回放事件公開時間軸加以檢驗。

The replay shows that the breach did not depend on a single failure. Credentials stolen from a third party's personal device, a VPN without MFA and alerts that no one acted on each allowed the attack to continue. Any one of the plan's controls for these stages could have stopped or shortened it before about 520GB of data was taken.

回放結果顯示，此事件並非源自單一失誤。從第三方個人裝置竊得的憑證、未要求 MFA 的 VPN，以及無人處理的告警，都讓攻擊得以持續。只要計畫中針對這些階段的任一控制發揮作用，就可能在約 520GB 資料遭竊之前阻止或縮短攻擊。

The highest-priority actions are phishing-resistant MFA on all remote and privileged access, and privileged access management for third parties. Extortion and publication of health data remains a Medium residual risk, because once data has been stolen the plan can reduce harm to customers but cannot prevent publication.

最優先的改善行動為所有遠端與特權存取使用抗釣魚 MFA，以及對第三方實施特權存取管理。勒索與健康資料公開仍屬中度殘餘風險，因為資料一旦遭竊，計畫只能減輕對客戶的傷害，無法阻止資料被公開。

<br />
<br />

---------

<h2>Security Insight｜安全洞察</h2>

Third-party access is part of the organisation's own attack surface. In the alleged chain of events, the first failure happened on a contractor's personal device that Medibank did not manage. Requirements for third-party administrators, such as managed devices, MFA and just-in-time privilege, need to be enforced by technical controls as well as written into contracts.

第三方存取屬於組織本身攻擊面的一部分。在被指控的事件經過中，第一個失誤發生在 Medibank 未納管的承包商個人裝置上。對第三方管理員的要求，例如受管理裝置、MFA 與即時特權，除了寫入合約，也必須以技術控制強制執行。

Detection tools only work when someone owns the alerts. The OAIC alleges that EDR alerts were generated within days of the attacker logging on, but they were sent to a mailbox and not triaged or escalated. Outsourcing monitoring does not transfer responsibility, so triage times and escalation paths need to be defined and checked.

偵測工具只有在告警有人負責時才能發揮作用。OAIC 指控，攻擊者登入後數天內 EDR 即產生告警，但告警被寄送至信箱，未被分級或升級。將監控委外並不會轉移責任，因此必須明確訂定並定期檢查分級時限與升級流程。

Data that is no longer needed is still data that can be stolen. The breach affected former as well as current customers, which shows how retention decisions shape the scale of harm. Deleting data once it is no longer required is a security control, not only a privacy obligation.

不再需要的資料仍然可能遭竊。此事件同時影響現有與前客戶，顯示資料保存決策會影響損害規模。在資料不再需要時予以刪除，不僅是隱私義務，也是一項資安控制。

The consequences of a breach continue long after recovery. Medibank faced a $250 million increase in its capital requirement from APRA, civil penalty proceedings from the OAIC and a class action, years after the systems were restored. An incident response plan therefore needs to cover regulator engagement and evidence handling as well as the technical response.

外洩事件的後果在系統復原後仍會持續多年。Medibank 在系統恢復多年後，仍面臨 APRA 提高 2.5 億澳元資本要求、OAIC 的民事罰款訴訟及集體訴訟。因此，事件應變計畫除了技術應變，也必須涵蓋與主管機關的溝通及證據處理。

<br />
<br />

---------

<h2>Reference｜參考</h2>

* [UniSQ] [CIS6707 Cyber Incident Management and Response](https://handbook-guide.unisq.edu.au/course/2025/CIS6707?year=2025)<br/>
* [OAIC] [Medibank data breach: alleged timeline](https://www.oaic.gov.au/__data/assets/pdf_file/0037/228979/Medibank-data-breach-alleged-timeline-infographic.pdf)<br/>
* [OAIC] [Australian Information Commissioner v Medibank Private Limited, concise statement](https://www.oaic.gov.au/__data/assets/pdf_file/0025/221974/Australian-Information-Commissioner-v-Medibank-Private-Limited-concise-statement.pdf)<br/>
* [APRA] [APRA takes action against Medibank Private in relation to cyber incident](https://www.apra.gov.au/news-and-publications/apra-takes-action-against-medibank-private-relation-cyber-incident)<br/>
* [APRA] [Prudential Standard CPS 234 Information Security](https://www.apra.gov.au/standards/cps-234)<br/>
* [OAIC] [Quick reference guide for responding to data breaches](https://www.oaic.gov.au/privacy/notifiable-data-breaches/quick-reference-guide-for-responding-to-data-breaches)<br/>
* [NIST] [SP 800-61 Rev. 3, Incident Response Recommendations and Considerations for Cybersecurity Risk Management](https://csrc.nist.gov/pubs/sp/800/61/r3/final)<br/>
* [NIST] [The NIST Cybersecurity Framework (CSF) 2.0](https://doi.org/10.6028/NIST.CSWP.29)<br/>
<br/>

# Cyber Incident Response Plan for a Health Insurer: <br/>Informed by a 2022 Data Breach

健康保險公司網路事件應變計畫：借鏡 2022 年資料外洩事件

<br/>

---------

<h2>Outline｜專題簡介</h2>

This project develops a cyber incident response plan for Coralbay Health, a fictional Australian private health insurer that holds member health and claims data and relies on third-party IT service providers and a managed security provider. Using a fictional organisation allows the plan to define internal details such as roles, risk owners and control status without describing any real company.

本專題為 Coralbay Health 制定網路事件應變計畫。Coralbay Health 是一家虛構的澳洲私人健康保險公司，持有會員健康與理賠資料，並仰賴第三方 IT 服務商與委外資安服務商。採用虛構組織，使計畫能自由設定角色、風險負責人與控制狀態等內部細節，而不涉及任何真實公司的內部狀況。

The plan is informed by a real case: the data breach Medibank disclosed in October 2022, which exposed the personal and health information of about 9.7 million current and former customers. After Medibank refused to pay a ransom, stolen records were published on the dark web between November and December 2022.

本計畫以真實個案作為參考：Medibank 於 2022 年 10 月揭露的資料外洩事件，約 970 萬名現有與前客戶的個人與健康資訊遭外洩。在 Medibank 拒絕支付贖金後，遭竊紀錄於 2022 年 11 月至 12 月間陸續在暗網公開。

According to the concise statement filed by the Australian Information Commissioner, a third-party IT worker's credentials were stolen by malware, the VPN did not require multi-factor authentication, and security alerts were not appropriately triaged or escalated. These are allegations before the Federal Court, which had not made findings at the time of writing. This portfolio is based on public sources and is not affiliated with Medibank.

依據澳洲資訊專員提出的起訴摘要，第三方 IT 人員的憑證遭惡意程式竊取，VPN 未要求多重要素驗證，且資安告警未被適當分級或升級。上述內容為聯邦法院審理中的指控，截至撰寫時法院尚未做出認定。本作品集依據公開資料撰寫，與 Medibank 無任何關係。

The plan covers response phases mapped to NIST CSF 2.0, a RACI matrix for seven roles and six complex risks to the plan. The public timeline of the Medibank case is then read against Coralbay's plan as a case reference, and the lessons are applied back to Coralbay as prioritised remediation actions.

計畫內容包括對應 NIST CSF 2.0 的應變階段、七個角色的 RACI 權責矩陣，以及計畫面臨的六項複雜風險。接著以 Coralbay 的計畫對照 Medibank 個案的公開時間軸作為個案參考，並將經驗教訓套用回 Coralbay，轉化為具優先順序的改善行動。

<br/>

---------

<h2>Key Learning Outcomes｜主要學習成果</h2>

* Structure an incident response plan by phase and map each phase to NIST CSF 2.0 functions<br/>
依階段架構事件應變計畫，並將各階段對應至 NIST CSF 2.0 功能

* Assign incident responsibilities with a RACI matrix, including third-party IT providers<br/>
以 RACI 矩陣分配事件權責，並納入第三方 IT 服務商

* Build APRA CPS 234 and Notifiable Data Breaches deadlines into the response<br/>
將 APRA CPS 234 與資料外洩通報機制 (NDB) 的時限納入應變流程

* Identify and score complex risks that could cause the plan to fail<br/>
識別並評估可能導致計畫失效的複雜風險

* Use a real breach as a case reference while keeping internal details fictional<br/>
以真實外洩事件作為個案參考，同時將內部細節維持為虛構設定

* Read a public incident timeline against a plan to show where each control applies<br/>
以應變計畫對照公開的事件時間軸，說明各項控制的適用時點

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
| Case Analysis <br/>個案分析                          | OAIC Concise Statement, Case Reference Timeline <br/>OAIC 起訴摘要、個案參考時間軸 |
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

* Assess Complex Risks to the Plan<br/>
評估計畫面臨的複雜風險

* Read the Case Reference Against the Plan<br/>
以應變計畫對照個案參考

* Apply Lessons Learned and Prioritise Remediation<br/>
套用經驗教訓並排定改善優先順序

<br/>

---------

<h2>Practice｜實踐</h2>

<p align="center">
<b>Task 1: Response Phases and Key Activities<br/> (應變階段與關鍵活動)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Response Phases and Key Activities"/>
<br />
* Defined seven response phases for Coralbay Health, each mapped to a NIST CSF 2.0 function, <br/>with a lead role, expected evidence and a target time.<br/>
為 Coralbay Health 定義七個應變階段，每個階段皆對應一項 NIST CSF 2.0 功能，並設定主導角色、應留存的證據與目標時間<br/>
<br />
* Included MFA for third-party access and alerts routed to a staffed queue instead of a mailbox, <br/>drawing on the weaknesses alleged in the case reference.<br/>
參考個案中被指控的弱點，將第三方存取須使用 MFA，以及告警須送入有專人處理的佇列而非信箱納入計畫<br/>
<br />
<br />
<b>Task 2: Roles and Responsibilities<br/> (角色與權責)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Roles and Responsibilities RACI"/>
<br />
* Built a RACI matrix for seven roles across seven key activities, including a Third-Party Manager <br/>responsible for revoking provider access during containment.<br/>
為七個角色建立涵蓋七項關鍵活動的 RACI 矩陣，並設置第三方管理窗口，負責在圍堵階段撤銷服務商存取權<br/>
<br />
* Placed accountability for regulator notification and the extortion decision with the CEO, <br/>with one accountable role per activity.<br/>
主管機關通報與勒索決策的最終責任由執行長承擔，並確保每項活動僅有一位最終負責角色<br/>
<br />
<br />
<b>Task 3: Complex Risks to the Plan<br/> (計畫面臨的複雜風險)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Complex Risks to the Plan"/>
<br />
* Identified six risks to Coralbay's plan, from compromised third-party credentials <br/>to regulatory and legal consequences, and linked each to the response phase it affects.<br/>
識別 Coralbay 計畫面臨的六項風險，涵蓋第三方憑證遭竊到監管與法律後果，並將每項風險連結至其影響的應變階段<br/>
<br />
* Rated remote access without MFA as the highest risk at 25; with the planned solutions, <br/>no risk remains High.<br/>
無需 MFA 即可遠端存取的風險評分最高，達 25 分；規劃的解決方案落實後，已無高風險項目<br/>
<br />
<br />
<b>Task 4-1: Case Reference, Initial Access to Detection<br/> (個案參考：初始存取至偵測)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Case Reference Initial Access to Detection"/>
<br />
* Read the OAIC's alleged timeline from August to October 2022 against Coralbay's plan, <br/>linking each event to the related risk in the register.<br/>
以 Coralbay 的計畫對照 OAIC 指控的 2022 年 8 月至 10 月時間軸，並將每個事件連結至風險登錄表中的對應風險<br/>
<br />
* According to the alleged timeline, about seven weeks passed between the first VPN logon <br/>and the identification of the activity.<br/>
依指控時間軸，從首次登入 VPN 到發現異常活動之間約相隔七週<br/>
<br />
<br />
<b>Task 4-2: Case Reference, Extortion to Regulatory Action<br/> (個案參考：勒索至監管行動)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Case Reference Extortion to Regulatory Action"/>
<br />
* Compared the extortion, notification and publication stages with Coralbay's plan steps, <br/>noting that the OAIC notification fell within the NDB assessment period.<br/>
將勒索、通報與資料公開階段與 Coralbay 的計畫步驟比較，並確認向 OAIC 的通報落在 NDB 評估期限內<br/>
<br />
<br />
<b>Task 5: Lessons Applied to Coralbay Health<br/> (套用至 Coralbay Health 的經驗教訓)</b><br/>
<img src="截圖網址" height="80%" width="80%" alt="Lessons Applied to Coralbay Health"/>
<br />
* Turned five lessons from the case reference into remediation actions for Coralbay, <br/>each with an owner, a priority and a link to the risk register.<br/>
將個案參考的五項經驗教訓轉化為 Coralbay 的改善行動，每項皆有負責人、優先順序並連結至風險登錄表<br/>
<br />
<br />
</p>

---------

<h2>Results｜專題結論</h2>

This project produced an incident response plan for Coralbay Health covering response phases, roles, regulatory notification and six complex risks. The plan was tested by reading the public timeline of the Medibank breach against it, with each event linked to a related risk or plan step.

本專題為 Coralbay Health 制定事件應變計畫，涵蓋應變階段、角色、主管機關通報與六項複雜風險，並以 Medibank 外洩事件的公開時間軸加以對照檢驗，將每個事件連結至對應的風險或計畫步驟。

The case reference suggests that a breach of this kind rarely depends on a single control. In the alleged sequence, stolen third-party credentials, a VPN without MFA and alerts that were not escalated each allowed the activity to continue. For Coralbay, controls at any of these stages might have shortened an attack or reduced its impact.

個案參考顯示，此類外洩事件通常不只取決於單一控制。在被指控的事件經過中，遭竊的第三方憑證、未要求 MFA 的 VPN，以及未被升級的告警，都讓攻擊活動得以持續。對 Coralbay 而言，只要在這些階段中的任一處落實控制，就可能縮短攻擊時間或降低損害。

The highest-priority actions for Coralbay are phishing-resistant MFA on all remote and privileged access, and privileged access management for third parties. Extortion and publication of health data remains a Medium residual risk, because once data has been stolen the plan can reduce harm to members but cannot prevent publication.

Coralbay 最優先的改善行動為所有遠端與特權存取使用抗釣魚 MFA，以及對第三方實施特權存取管理。勒索與健康資料公開仍屬中度殘餘風險，因為資料一旦遭竊，計畫只能減輕對會員的傷害，無法阻止資料被公開。

<br />
<br />

---------

<h2>Security Insight｜安全洞察</h2>

Third-party access is part of an organisation's own attack surface. In the case reference, the alleged chain of events began with credentials belonging to a contractor rather than an employee. Requirements for third-party administrators, such as managed devices, MFA and just-in-time privilege, need to be enforced by technical controls as well as written into contracts.

第三方存取屬於組織本身攻擊面的一部分。在個案參考中，被指控的事件經過始於承包商而非員工的憑證。對第三方管理員的要求，例如受管理裝置、MFA 與即時特權，除了寫入合約，也必須以技術控制強制執行。

Detection tools only work when someone is responsible for the alerts. The OAIC alleges that EDR alerts were generated within days of the first logon but were not appropriately triaged or escalated. Outsourcing monitoring does not transfer responsibility, so triage times and escalation paths need to be defined and checked.

偵測工具只有在告警有人負責時才能發揮作用。OAIC 指控，首次登入後數天內 EDR 即產生告警，但未被適當分級或升級。將監控委外並不會轉移責任，因此必須明確訂定並定期檢查分級時限與升級流程。

Data that is no longer needed is still data that can be stolen. The Medibank breach affected former as well as current customers, which shows how retention decisions shape the scale of harm. Deleting data once it is no longer required is a security control, not only a privacy obligation.

不再需要的資料仍然可能遭竊。Medibank 事件同時影響現有與前客戶，顯示資料保存決策會影響損害規模。在資料不再需要時予以刪除，不僅是隱私義務，也是一項資安控制。

The consequences of a breach continue long after recovery. Following the incident, APRA raised Medibank's capital requirement by $250 million and the OAIC began civil penalty proceedings. An incident response plan therefore needs to cover regulator engagement and evidence handling as well as the technical response.

外洩事件的後果在系統復原後仍會持續。事件發生後，APRA 將 Medibank 的資本要求提高 2.5 億澳元，OAIC 也提起民事罰款訴訟。因此，事件應變計畫除了技術應變，也必須涵蓋與主管機關的溝通及證據處理。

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

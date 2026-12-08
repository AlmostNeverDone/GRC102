**# Coralbay Health Cyber Incident Response Plan

Coralbay Health 網路事件應變計畫

<br/>

---------

<h2 id="document-control">Document Control｜文件管控</h2>

| Item (項目) | Detail (內容) |
| --- | --- |
| Version <br/>版本 | 1.0 |
| Owner <br/>負責人 | CIO <br/>資訊長 |
| Approved by <br/>核准人 | CEO <br/>執行長 |
| Review cycle <br/>審查週期 | Every year, and after every P1 incident or exercise <br/>每年一次，以及每次 P1 事件或演練後 |
| Classification <br/>機密等級 | Internal <br/>內部使用 |
| Framework <br/>框架 | [ISO/IEC 27035-1:2023](https://www.iso.org/standard/78973.html), cross-referenced to [NIST SP 800-61 Rev. 3](https://doi.org/10.6028/NIST.SP.800-61r3) and [NIST CSF 2.0](https://doi.org/10.6028/NIST.CSWP.29) <br/>ISO/IEC 27035-1:2023，並對照 NIST SP 800-61 Rev. 3 與 NIST CSF 2.0 |

<br/>

---------

<h2 id="contents">Contents｜目錄</h2>

1. [Purpose｜目的](#s1)
2. [Scope｜範圍](#s2)
3. [Objective｜目標](#s3)
4. [Plan Structure｜計畫架構](#s4)
5. [Severity Levels｜嚴重度分級](#s5)
6. [Roles and Responsibilities｜角色與權責](#s6)
7. [Communications｜溝通](#s7)
8. [Plan and Prepare｜規劃與準備](#s8)
9. [Detect and Report｜偵測與通報](#s9)
10. [Assess and Decide｜評估與決策](#s10)
11. [Contain｜圍堵](#s11)
12. [Eradicate｜根除](#s12)
13. [Recover｜復原](#s13)
14. [Notify Regulators and Individuals｜通報主管機關與當事人](#s14)
15. [Learn Lessons｜經驗學習](#s15)
16. [Testing and Maintenance｜測試與維護](#s16)
17. [Basis of Response Times｜回應時間的依據](#s17)
18. [Reference｜參考](#reference)

<br/>

---------

<h2 id="s1">1. Purpose｜目的</h2>

This plan sets out how Coralbay limits harm to members and restores normal operations when an information security incident occurs, while meeting its obligations under APRA [Prudential Standard CPS 234](https://www.apra.gov.au/standards/cps-234) and the [Notifiable Data Breaches (NDB) scheme](https://www.oaic.gov.au/privacy/notifiable-data-breaches) in the [Privacy Act 1988](https://www.legislation.gov.au/C2004A03712/latest/text).

本計畫說明 Coralbay 發生資訊安全事件時，如何降低對會員的傷害並恢復正常營運，同時履行 APRA [審慎標準 CPS 234](https://www.apra.gov.au/standards/cps-234) 與[《1988 年隱私法》](https://www.legislation.gov.au/C2004A03712/latest/text)[資料外洩通報 (NDB) 制度](https://www.oaic.gov.au/privacy/notifiable-data-breaches)的義務。

<br/>

---------

<h2 id="s2">2. Scope｜範圍</h2>

The plan covers member, claims and former-customer data, and all systems operated by Coralbay, its third-party IT providers and its managed security provider. It applies to all staff and to providers acting on Coralbay's behalf.

本計畫涵蓋會員、理賠與前客戶資料，以及由 Coralbay、其第三方 IT 服務商與委外資安服務商營運的所有系統，適用於全體員工及代表 Coralbay 執行工作的服務商。

<br/>

---------

<h2 id="s3">3. Objective｜目標</h2>

The primary objective is to contain a P1 incident before data can be extracted at scale. Preventing every intrusion is not realistic; limiting how long an attacker keeps access is. Once data has been taken, the plan can reduce harm but cannot reverse the loss, so the response is designed to act before that point.

首要目標是在資料遭大規模竊取之前完成 P1 事件的圍堵。阻止所有入侵並不實際，縮短攻擊者持有存取權的時間才是可行目標。資料一旦遭竊，計畫只能減輕傷害而無法挽回，因此應變設計必須在那之前發揮作用。

<br/>

---------

<h2 id="s4">4. Plan Structure｜計畫架構</h2>

| ISO/IEC 27035-1 Phase (ISO/IEC 27035-1 階段) | Plan Section (計畫章節) | NIST CSF 2.0 Function (NIST CSF 2.0 功能) |
| --- | --- | --- |
| Plan and prepare <br/>規劃與準備 | 5-8 | Govern, Identify, Protect <br/>治理、識別、保護 |
| Detect and report <br/>偵測與通報 | 9 | Detect <br/>偵測 |
| Assess and decide <br/>評估與決策 | 10 | Detect, Respond <br/>偵測、回應 |
| Respond <br/>回應 | 11-14 | Respond, Recover <br/>回應、復原 |
| Learn lessons <br/>經驗學習 | 15-16 | Identify (Improvement) <br/>識別 (改善) |

<br/>

---------

<h2 id="s5">5. Severity Levels｜嚴重度分級</h2>

| Level (等級) | Definition (定義) | Triage (分級時限) | Containment (圍堵時限) | Escalation (升級對象) |
| --- | --- | --- | --- | --- |
| P1 Critical <br/>P1 重大 | Confirmed or likely compromise of privileged access to systems holding member data; active data extraction; extortion <br/>確認或可能遭入侵的特權存取，且涉及存放會員資料的系統；正在進行的資料竊取；勒索 | 1 hour <br/>1 小時 | 4 hours <br/>4 小時 | CIO immediately; CEO and Privacy & Legal within 2 hours <br/>立即通知資訊長；2 小時內通知執行長與隱私與法務 |
| P2 High <br/>P2 高 | Suspicious privileged or remote access not yet confirmed <br/>尚未確認的可疑特權或遠端存取 | 4 hours <br/>4 小時 | 24 hours <br/>24 小時 | IR Lead and CIO <br/>事件應變負責人與資訊長 |
| P3 Medium <br/>P3 中 | Single anomalous event with no evidence of access to member data <br/>單一異常事件，且無存取會員資料的跡象 | 1 business day <br/>1 個工作天 | 3 business days <br/>3 個工作天 | IR Lead; Third-Party Manager if a provider account is involved <br/>事件應變負責人；涉及服務商帳號時通知第三方管理窗口 |
| P4 Low <br/>P4 低 | Blocked attempt or policy breach with no impact <br/>已阻擋的嘗試或無影響的政策違規 | 3 business days <br/>3 個工作天 | Not required <br/>無須圍堵 | Handled as a service request <br/>以服務請求處理 |

Severity can be raised at any time as evidence changes. Severity sets the response pace; it does not decide whether a notification is required, which is assessed separately in Section 14. The basis for each response time is recorded in Section 17.

嚴重度可隨證據變化隨時升級。嚴重度決定應變的節奏，但不決定是否需要通報；通報與否另於第 14 節評估。各回應時間的依據記錄於第 17 節。

<br/>

---------

<h2 id="s6">6. Roles and Responsibilities｜角色與權責</h2>

* CEO: accountable for regulator notification, extortion decisions and external statements<br/>
執行長：對主管機關通報、勒索決策與對外聲明負最終責任

* CIO: accountable for the technical response and owner of this plan<br/>
資訊長：對技術應變負最終責任，並負責本計畫

* IR Lead: runs triage and the response, and keeps the incident record<br/>
事件應變負責人：主導分級與應變，並維護事件紀錄

* IT Operations: carries out containment, eradication and recovery<br/>
資訊維運：執行圍堵、根除與復原

* Privacy & Legal: assesses notification obligations and liaises with APRA, the OAIC and law enforcement<br/>
隱私與法務：評估通報義務，並與 APRA、OAIC 及執法機關聯繫

* Communications: prepares messages to members, investors and media<br/>
公關溝通：準備對會員、投資人與媒體的訊息

* Third-Party Manager: revokes and verifies provider access, and requests evidence from providers<br/>
第三方管理窗口：撤銷與查證服務商存取權，並向服務商索取證據

| Activity (活動) | CEO (執行長) | CIO (資訊長) | IR Lead (事件應變負責人) | IT Ops (資訊維運) | Privacy & Legal (隱私與法務) | Comms (公關溝通) | Third-Party Mgr (第三方管理窗口) |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| Triage, declare and set severity <br/>分級、宣告並判定嚴重度 | I | A | R | C | C | I | C |
| Contain and revoke third-party access <br/>圍堵並撤銷第三方存取 | I | A | R | R | I | I | R |
| Assess breach and notify regulators <br/>評估外洩並通報主管機關 | A | C | C | I | R | C | I |
| Decide on an extortion demand <br/>決定如何回應勒索要求 | A | C | C | I | R | C | I |
| Communicate with members and media <br/>與會員及媒體溝通 | A | C | I | I | C | R | I |
| Restore systems and confirm integrity <br/>還原系統並確認完整性 | I | A | C | R | I | I | C |
| Post-incident review and remediation <br/>事後檢討與改善 | I | A | R | C | C | C | C |

R = Responsible (does the work), A = Accountable (single role that signs off), C = Consulted, I = Informed.

R = 執行者，A = 負責核定的唯一角色，C = 諮詢對象，I = 知會對象。

<br/>

---------

<h2 id="s7">7. Communications｜溝通</h2>

| Audience (對象) | Content (內容) | Trigger and Cadence (時機與頻率) | Owner (負責人) |
| --- | --- | --- | --- |
| CEO and Board <br/>執行長與董事會 | Known impact, open questions, containment status and decisions needed <br/>已知影響、待釐清事項、圍堵狀態與待決事項 | At P1 declaration, then every 2 hours until contained; daily after <br/>宣告 P1 時，之後圍堵前每 2 小時一次；其後每日一次 | CIO <br/>資訊長 |
| Technology and business owners <br/>技術與業務負責人 | Affected services, approved actions, change freeze, workarounds <br/>受影響服務、核准行動、變更凍結、替代作業 | At activation and at each scope change <br/>啟動時及每次範圍變動時 | IR Lead <br/>事件應變負責人 |
| Privacy & Legal <br/>隱私與法務 | Data types, affected people, awareness time, evidence held <br/>資料類型、受影響對象、知悉時間、已保全證據 | Immediately when member or health data may be involved <br/>可能涉及會員或健康資料時立即通知 | IR Lead <br/>事件應變負責人 |
| APRA | Material information security incident notice <br/>重大資訊安全事件通報 | Within 72 hours of awareness ([CPS 234](https://www.apra.gov.au/standards/cps-234)) <br/>知悉後 72 小時內 ([CPS 234](https://www.apra.gov.au/standards/cps-234)) | Privacy & Legal <br/>隱私與法務 |
| OAIC and affected members <br/>OAIC 與受影響會員 | Eligible data breach statement and steps members can take <br/>應通報資料外洩聲明與會員可採取的措施 | As soon as practicable after reasonable grounds are reached <br/>有合理理由相信後儘速通知 | Privacy & Legal; Communications <br/>隱私與法務；公關溝通 |
| AFP and [ASD's ACSC](https://www.cyber.gov.au/report-a-cyber-security-incident) <br/>AFP 與 [ASD 轄下 ACSC](https://www.cyber.gov.au/report-a-cyber-security-incident) | Extortion contact, indicators, preserved evidence <br/>勒索聯繫、入侵指標、已保全證據 | On extortion contact or confirmed criminal activity <br/>收到勒索聯繫或確認犯罪活動時 | Privacy & Legal <br/>隱私與法務 |
| Third-party providers <br/>第三方服務商 | Access suspension, evidence requests and deadlines <br/>存取暫停、證據要求與期限 | When a provider account or system is involved <br/>涉及服務商帳號或系統時 | Third-Party Manager <br/>第三方管理窗口 |
| Media and investors <br/>媒體與投資人 | Approved statements only; no speculation or investigative detail <br/>僅限核准的聲明；不臆測、不揭露調查細節 | When disclosure is required or the incident becomes public <br/>須公開揭露或事件已公開時 | Communications; CEO <br/>公關溝通；執行長 |

During a P1 incident, the response team uses an out-of-band channel, because an attacker with network access may be able to read corporate email and chat. Provider requests are verified by calling a known number, never by replying to the message or account in question.

P1 事件期間，應變團隊使用帶外溝通管道，因為取得網路存取權的攻擊者可能讀得到公司郵件與即時通訊。服務商的請求一律以已知電話號碼回撥查證，不得直接回覆可疑訊息或帳號。

<br/>

---------

<h2 id="s8">8. Plan and Prepare｜規劃與準備</h2>

* Keep an inventory of member, claims and former-customer data, with an owner for each data set<br/>
維護會員、理賠與前客戶資料清冊，並為每個資料集指定負責人

* Enforce phishing-resistant MFA on all remote and privileged access, including third-party providers<br/>
所有遠端與特權存取 (包括第三方服務商) 強制使用抗釣魚 MFA

* Give provider administrators just-in-time access from managed devices only<br/>
服務商管理員僅能透過受管理裝置取得即時權限

* Maintain playbooks for extortion, data breach and phishing, and a Board-approved ransom policy<br/>
維護勒索、資料外洩與釣魚應變劇本，以及董事會核准的贖金政策

* Keep current contact lists for APRA, the OAIC, ASD's ACSC, the AFP and every provider<br/>
維護 APRA、OAIC、ASD 轄下 ACSC、AFP 及所有服務商的最新聯絡清單

* Pre-approve notification templates and an out-of-band communication channel<br/>
預先核准通報範本與帶外溝通管道

<br/>

---------

<h2 id="s9">9. Detect and Report｜偵測與通報</h2>

* EDR, SIEM and identity alerts go to a staffed queue with triage times from Section 5, never to a shared mailbox<br/>
EDR、SIEM 與身分告警送入依第 5 節分級時限處理的值班佇列，不得送至共用信箱

* The managed security provider escalates under the matrix in its contract; missed triage times are reported monthly<br/>
委外資安服務商依合約中的升級矩陣升級；逾時未分級的告警每月提報

* Alerts on privileged or provider accounts from a new device or location are rated at least P3 and verified out-of-band<br/>
特權或服務商帳號自新裝置或新地點登入的告警至少評為 P3，並以帶外管道查證

* Any staff member who suspects an incident reports it to the IR Lead<br/>
任何員工懷疑發生事件時，皆應通報事件應變負責人

<br/>

---------

<h2 id="s10">10. Assess and Decide｜評估與決策</h2>

The IR Lead decides whether an event is an incident, sets its severity and, for P1 and P2, declares the incident with the CIO. The declaration time is recorded because it starts the APRA clock and the NDB assessment. Every decision record separates what is confirmed, what is assumed and what is still unknown.

事件應變負責人判定事件是否構成資安事件並設定嚴重度；P1 與 P2 事件則與資訊長共同宣告。宣告時間必須記錄，因為它啟動 APRA 計時與 NDB 評估。每份決策紀錄都要區分已確認、假設與仍未知的事項。

<br/>

---------

<h2 id="s11">11. Contain｜圍堵</h2>

| Action (行動) | Evidence that it worked (生效證據) |
| --- | --- |
| Disable compromised and provider accounts <br/>停用遭入侵帳號與服務商帳號 | Sign-in attempt with the account is denied <br/>以該帳號嘗試登入遭拒 |
| Revoke VPN sessions and tokens <br/>撤銷 VPN 工作階段與權杖 | No active session remains for the account in VPN and identity logs <br/>VPN 與身分紀錄中該帳號已無作用中的工作階段 |
| Isolate affected hosts <br/>隔離受影響主機 | EDR shows the host isolated; no new connections in firewall logs <br/>EDR 顯示主機已隔離；防火牆紀錄無新連線 |
| Block outbound data channels <br/>封鎖資料外傳管道 | Egress monitoring shows no further transfers from the affected segment <br/>外傳監控顯示受影響區段已無後續傳輸 |
| Preserve evidence <br/>保全證據 | Memory and disk images hashed and logged in the evidence register <br/>記憶體與磁碟映像已計算雜湊值並登錄於證據清冊 |

Containment is complete only when every action has evidence that it took effect, not when the request is sent. If harmful activity continues, the incident returns to active response and the scope is reassessed.

只有在每項行動都有已生效的證據時，圍堵才算完成，而不是送出請求就算完成。若有害活動仍在持續，事件即回到應變階段並重新評估範圍。

<br/>

---------

<h2 id="s12">12. Eradicate｜根除</h2>

* Remove attacker tools and persistence, and rebuild hosts where integrity cannot be confirmed<br/>
移除攻擊者工具與持續性機制；無法確認完整性的主機一律重建

* Reset privileged and service account credentials used on affected hosts<br/>
重設受影響主機上使用過的特權與服務帳號憑證

* Hunt across other hosts for the same account, tools and connections<br/>
於其他主機搜尋相同帳號、工具與連線

* Replace shared provider credentials with named, time-limited access<br/>
以具名、限時的存取權取代服務商共用憑證

Systems are not restored while attacker access may remain.

攻擊者存取可能仍存在時，不得還原系統。

<br/>

---------

<h2 id="s13">13. Recover｜復原</h2>

Systems are restored from clean images within the recovery time objectives set by the business impact analysis. Recovery is accepted only when all of the following are met:

系統須於業務衝擊分析訂定的復原時間目標 (RTO) 內，以乾淨映像還原。只有在下列條件全部符合時，復原才算完成：

* Trusted source: images, configuration and admin accounts used for the restore are verified clean<br/>
可信來源：還原所用的映像、組態與管理帳號皆確認乾淨

* Business function: the business owner confirms member and claims services work as expected<br/>
業務功能：業務負責人確認會員與理賠服務正常運作

* Old access denied: a controlled test shows the attacker's former route no longer works<br/>
舊存取路徑已失效：受控測試證明攻擊者原本的存取路徑已無法使用

* Monitoring in place: alerts for the affected systems reach the staffed queue<br/>
監控就緒：受影響系統的告警可送達值班佇列

* Exceptions owned: any open limitation has an owner, a deadline and a recorded risk acceptance<br/>
例外有人負責：所有未解決的限制皆有負責人、期限與風險接受紀錄

Affected systems remain under enhanced monitoring for at least 7 days after recovery is accepted.

復原完成後，受影響系統至少持續加強監控 7 天。

<br/>

---------

<h2 id="s14">14. Notify Regulators and Individuals｜通報主管機關與當事人</h2>

* APRA: notify a material information security incident within 72 hours of becoming aware of it ([CPS 234, paragraph 35](https://www.apra.gov.au/standards/cps-234))<br/>
APRA：知悉重大資訊安全事件後 72 小時內通報 ([CPS 234 第 35 段](https://www.apra.gov.au/standards/cps-234))

* NDB scheme: if an eligible data breach is suspected, complete an assessment within 30 days ([Privacy Act 1988, s 26WH](https://www.legislation.gov.au/C2004A03712/latest/text))<br/>
NDB 制度：懷疑發生應通報資料外洩時，須於 30 天內完成評估 ([1988 年隱私法第 26WH 條](https://www.legislation.gov.au/C2004A03712/latest/text))

* Once there are reasonable grounds to believe an eligible data breach has occurred, notify the OAIC and affected individuals as soon as practicable ([ss 26WK-26WL](https://www.legislation.gov.au/C2004A03712/latest/text))<br/>
有合理理由相信已發生應通報資料外洩時，須儘速通知 OAIC 與受影響個人 ([第 26WK 至 26WL 條](https://www.legislation.gov.au/C2004A03712/latest/text))

* Record the awareness time, the decision, its rationale and proof of submission for every notification decision<br/>
每項通報決策都須記錄知悉時間、決策內容、理由與送件證明

<br/>

---------

<h2 id="s15">15. Learn Lessons｜經驗學習</h2>

A post-incident review is held within 10 business days of closure. It identifies which assumption failed first, what evidence changed decisions and what the team could not observe. Each remediation action has an owner, a priority and a test that proves it works; an action is not closed when a document is merely updated.

事件結案後 10 個工作天內舉行事後檢討，找出最先失效的假設、改變決策的證據，以及團隊無法觀察到的部分。每項改善行動都有負責人、優先順序，以及證明其有效的測試；僅更新文件不代表行動完成。

<b>Closure Checklist｜結案檢查表</b>

* Scope separates confirmed impact, assessed exposure and unexamined systems<br/>
範圍紀錄區分已確認影響、評估暴露與尚未檢查的系統

* Containment and eradication have evidence that they took effect<br/>
圍堵與根除皆有已生效的證據

* All recovery acceptance criteria in Section 13 are met<br/>
第 13 節的復原驗收條件全部符合

* Every notification decision is recorded with its rationale<br/>
每項通報決策皆已記錄並附理由

* Evidence integrity and custody records are complete<br/>
證據完整性與保管紀錄齊全

* Residual risks have owners and either a remediation deadline or a recorded acceptance<br/>
殘餘風險皆有負責人，並有改善期限或風險接受紀錄

<br/>

---------

<h2 id="s16">16. Testing and Maintenance｜測試與維護</h2>

The plan is tested by tabletop exercise twice a year and reviewed every year and after every P1 incident or exercise. Each exercise tests both a path where the response succeeds and a path where it fails, so that notification, extortion and member support steps are also exercised.

本計畫每半年以桌上演練測試一次，並每年及每次 P1 事件或演練後審查。每次演練都同時測試應變成功與失敗的路徑，讓通報、勒索應變與會員支援步驟也能經過演練。

<br/>

---------

<h2 id="s17">17. Basis of Response Times｜回應時間的依據</h2>

| Time (時間) | Basis Type (依據類型) | Basis (依據) |
| --- | --- | --- |
| APRA notice within 72 hours <br/>72 小時內通報 APRA | Regulatory <br/>法規要求 | [CPS 234, paragraph 35](https://www.apra.gov.au/standards/cps-234) <br/>[CPS 234 第 35 段](https://www.apra.gov.au/standards/cps-234) |
| NDB assessment within 30 days <br/>30 天內完成 NDB 評估 | Regulatory <br/>法規要求 | [Privacy Act 1988, s 26WH](https://www.legislation.gov.au/C2004A03712/latest/text) <br/>[1988 年隱私法第 26WH 條](https://www.legislation.gov.au/C2004A03712/latest/text) |
| P1 triage 1 hour, containment 4 hours <br/>P1 分級 1 小時、圍堵 4 小時 | Assumption <br/>假設 | Containment must finish well inside the APRA window and before extraction at scale; in the case reference, bulk extraction began about one day after the first EDR alerts (alleged) <br/>圍堵須遠早於 APRA 期限完成，並早於大規模竊取；個案參考中大量竊取約於首批 EDR 告警後一天開始 (指控) |
| P2 triage 4 hours, containment 24 hours <br/>P2 分級 4 小時、圍堵 24 小時 | Assumption <br/>假設 | Resolved within one business day so a P2 can be raised to P1 before the next stage of an intrusion <br/>於一個工作天內處理，以便在入侵進入下一階段前升級為 P1 |
| P3 and P4 times <br/>P3 與 P4 時限 | Assumption <br/>假設 | Verified within normal working hours <br/>於正常工作時間內查證 |
| Board updates every 2 hours during P1 <br/>P1 期間每 2 小時向董事會更新 | Assumption <br/>假設 | Aligned with the P1 containment window so the Board sees each containment decision <br/>配合 P1 圍堵時限，使董事會掌握每項圍堵決策 |
| Enhanced monitoring 7 days <br/>加強監控 7 天 | Assumption <br/>假設 | Covers at least one full weekly business cycle after recovery <br/>涵蓋復原後至少一個完整的每週業務循環 |
| Post-incident review within 10 business days <br/>10 個工作天內完成事後檢討 | Assumption <br/>假設 | Lessons are captured while evidence and recollection are fresh <br/>趁證據與記憶仍清晰時整理經驗 |
| Recovery within RTOs <br/>於 RTO 內復原 | Assumption <br/>假設 | RTO values come from a business impact analysis outside this plan <br/>RTO 數值取自本計畫範圍外的業務衝擊分析 |

<br/>

---------

<h2 id="reference">Reference｜參考</h2>

* [APRA] [Prudential Standard CPS 234 Information Security](https://www.apra.gov.au/standards/cps-234)<br/>
* [Federal Register of Legislation] [Privacy Act 1988](https://www.legislation.gov.au/C2004A03712/latest/text)<br/>
* [OAIC] [Notifiable data breaches](https://www.oaic.gov.au/privacy/notifiable-data-breaches)<br/>
* [ASD's ACSC] [Report a cyber security incident](https://www.cyber.gov.au/report-a-cyber-security-incident)<br/>
* [ISO] [ISO/IEC 27035-1:2023 Information security incident management, Part 1: Principles and process](https://www.iso.org/standard/78973.html)<br/>
* [NIST] [SP 800-61 Rev. 3 Incident Response Recommendations and Considerations for Cybersecurity Risk Management](https://doi.org/10.6028/NIST.SP.800-61r3)<br/>
* [NIST] [The NIST Cybersecurity Framework (CSF) 2.0](https://doi.org/10.6028/NIST.CSWP.29)<br/>
<br/>
**# Coralbay Health Cyber Incident Response Plan

Coralbay Health 網路事件應變計畫

<br/>

---------

<h2 id="document-control">Document Control｜文件管控</h2>

| Item (項目) | Detail (內容) |
| --- | --- |
| Version <br/>版本 | 1.0 |
| Owner <br/>負責人 | CIO <br/>資訊長 |
| Approved by <br/>核准人 | CEO <br/>執行長 |
| Review cycle <br/>審查週期 | Every year, and after every P1 incident or exercise <br/>每年一次，以及每次 P1 事件或演練後 |
| Classification <br/>機密等級 | Internal <br/>內部使用 |
| Framework <br/>框架 | [ISO/IEC 27035-1:2023](https://www.iso.org/standard/78973.html), cross-referenced to [NIST SP 800-61 Rev. 3](https://doi.org/10.6028/NIST.SP.800-61r3) and [NIST CSF 2.0](https://doi.org/10.6028/NIST.CSWP.29) <br/>ISO/IEC 27035-1:2023，並對照 NIST SP 800-61 Rev. 3 與 NIST CSF 2.0 |

<br/>

---------

<h2 id="contents">Contents｜目錄</h2>

1. [Purpose｜目的](#s1)
2. [Scope｜範圍](#s2)
3. [Objective｜目標](#s3)
4. [Plan Structure｜計畫架構](#s4)
5. [Severity Levels｜嚴重度分級](#s5)
6. [Roles and Responsibilities｜角色與權責](#s6)
7. [Communications｜溝通](#s7)
8. [Plan and Prepare｜規劃與準備](#s8)
9. [Detect and Report｜偵測與通報](#s9)
10. [Assess and Decide｜評估與決策](#s10)
11. [Contain｜圍堵](#s11)
12. [Eradicate｜根除](#s12)
13. [Recover｜復原](#s13)
14. [Notify Regulators and Individuals｜通報主管機關與當事人](#s14)
15. [Learn Lessons｜經驗學習](#s15)
16. [Testing and Maintenance｜測試與維護](#s16)
17. [Basis of Response Times｜回應時間的依據](#s17)
18. [Reference｜參考](#reference)

<br/>

---------

<h2 id="s1">1. Purpose｜目的</h2>

This plan sets out how Coralbay limits harm to members and restores normal operations when an information security incident occurs, while meeting its obligations under APRA [Prudential Standard CPS 234](https://www.apra.gov.au/standards/cps-234) and the [Notifiable Data Breaches (NDB) scheme](https://www.oaic.gov.au/privacy/notifiable-data-breaches) in the [Privacy Act 1988](https://www.legislation.gov.au/C2004A03712/latest/text). Because Coralbay's systems are critical infrastructure assets, the plan also meets the cyber incident reporting duty in Part 2B of the [Security of Critical Infrastructure Act 2018](https://www.legislation.gov.au/C2018A00029/latest/text) (SOCI Act) and the ransomware payment reporting duty in Part 3 of the [Cyber Security Act 2024](https://www.legislation.gov.au/C2024A00098/latest/text).

本計畫說明 Coralbay 發生資訊安全事件時，如何降低對會員的傷害並恢復正常營運，同時履行 APRA 審慎標準 CPS 234 與《1988 年隱私法》資料外洩通報 (NDB) 制度的義務。由於 Coralbay 的系統屬於關鍵基礎設施資產，本計畫亦履行《2018 年關鍵基礎設施安全法》(SOCI 法) 第 2B 部的網路事件通報義務，以及《2024 年網路安全法》第 3 部的勒索贖金支付通報義務。

<br/>

---------

<h2 id="s2">2. Scope｜範圍</h2>

The plan covers member, claims and former-customer data, and all systems operated by Coralbay, its third-party IT providers and its managed security provider. It applies to all staff and to providers acting on Coralbay's behalf. Coralbay is assumed to hold more than AUD 500 million in total assets, the threshold at which the assets of a health insurer become critical insurance assets under the SOCI Act and its Definitions Rules.

本計畫涵蓋會員、理賠與前客戶資料，以及由 Coralbay、其第三方 IT 服務商與委外資安服務商營運的所有系統，適用於全體員工及代表 Coralbay 執行工作的服務商。本計畫假設 Coralbay 總資產超過 5 億澳幣，達到 SOCI 法及其定義規則中健康保險業者資產列為關鍵保險資產的門檻。

<br/>

---------

<h2 id="s3">3. Objective｜目標</h2>

The primary objective is to contain a P1 incident before data can be extracted at scale. Preventing every intrusion is not realistic; limiting how long an attacker keeps access is. Once data has been taken, the plan can reduce harm but cannot reverse the loss, so the response is designed to act before that point.

首要目標是在資料遭大規模竊取之前完成 P1 事件的圍堵。阻止所有入侵並不實際，縮短攻擊者持有存取權的時間才是可行目標。資料一旦遭竊，計畫只能減輕傷害而無法挽回，因此應變設計必須在那之前發揮作用。

<br/>

---------

<h2 id="s4">4. Plan Structure｜計畫架構</h2>

| ISO/IEC 27035-1 Phase (ISO/IEC 27035-1 階段) | Plan Section (計畫章節) | NIST CSF 2.0 Function (NIST CSF 2.0 功能) |
| --- | --- | --- |
| Plan and prepare <br/>規劃與準備 | 5-8 | Govern, Identify, Protect <br/>治理、識別、保護 |
| Detect and report <br/>偵測與通報 | 9 | Detect <br/>偵測 |
| Assess and decide <br/>評估與決策 | 10 | Detect, Respond <br/>偵測、回應 |
| Respond <br/>回應 | 11-14 | Respond, Recover <br/>回應、復原 |
| Learn lessons <br/>經驗學習 | 15-16 | Identify (Improvement) <br/>識別 (改善) |

<br/>

---------

<h2 id="s5">5. Severity Levels｜嚴重度分級</h2>

| Level (等級) | Definition (定義) | Triage (分級時限) | Containment (圍堵時限) | Escalation (升級對象) |
| --- | --- | --- | --- | --- |
| P1 Critical <br/>重大 | Confirmed or likely compromise of privileged access to systems holding member data; active data extraction; extortion <br/>確認或可能遭入侵的特權存取，且涉及存放會員資料的系統；正在進行的資料竊取；勒索 | 1 hour <br/>1 小時 | 4 hours <br/>4 小時 | CIO immediately; CEO and Privacy & Legal within 2 hours <br/>立即通知資訊長；2 小時內通知執行長與隱私與法務 |
| P2 High <br/>高 | Suspicious privileged or remote access not yet confirmed <br/>尚未確認的可疑特權或遠端存取 | 4 hours <br/>4 小時 | 24 hours <br/>24 小時 | IR Lead and CIO <br/>事件應變負責人與資訊長 |
| P3 Medium <br/>中 | Single anomalous event with no evidence of access to member data <br/>單一異常事件，且無存取會員資料的跡象 | 1 business day <br/>1 個工作天 | 3 business days <br/>3 個工作天 | IR Lead; Third-Party Manager if a provider account is involved <br/>事件應變負責人；涉及服務商帳號時通知第三方管理窗口 |
| P4 Low <br/>低 | Blocked attempt or policy breach with no impact <br/>已阻擋的嘗試或無影響的政策違規 | 3 business days <br/>3 個工作天 | Not required <br/>無須圍堵 | Handled as a service request <br/>以服務請求處理 |

Severity can be raised at any time as evidence changes. Severity sets the response pace; it does not decide whether a notification is required, which is assessed separately in Section 14. The basis for each response time is recorded in Section 17.

嚴重度可隨證據變化隨時升級。嚴重度決定應變的節奏，但不決定是否需要通報；通報與否另於第 14 節評估。各回應時間的依據記錄於第 17 節。

<br/>

---------

<h2 id="s6">6. Roles and Responsibilities｜角色與權責</h2>

* CEO: accountable for regulator notification, extortion decisions and external statements<br/>
執行長：對主管機關通報、勒索決策與對外聲明負最終責任

* CIO: accountable for the technical response and owner of this plan<br/>
資訊長：對技術應變負最終責任，並負責本計畫

* IR Lead: runs triage and the response, and keeps the incident record<br/>
事件應變負責人：主導分級與應變，並維護事件紀錄

* IT Operations: carries out containment, eradication and recovery<br/>
資訊維運：執行圍堵、根除與復原

* Privacy & Legal: assesses notification obligations and liaises with APRA, the OAIC and law enforcement<br/>
隱私與法務：評估通報義務，並與 APRA、OAIC 及執法機關聯繫

* Communications: prepares messages to members, investors and media<br/>
公關溝通：準備對會員、投資人與媒體的訊息

* Third-Party Manager: revokes and verifies provider access, and requests evidence from providers<br/>
第三方管理窗口：撤銷與查證服務商存取權，並向服務商索取證據

| Activity (活動) | CEO (執行長) | CIO (資訊長) | IR Lead (事件應變負責人) | IT Ops (資訊維運) | Privacy & Legal (隱私與法務) | Comms (公關溝通) | Third-Party Mgr (第三方管理窗口) |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| Triage, declare and set severity <br/>分級、宣告並判定嚴重度 | I | A | R | C | C | I | C |
| Contain and revoke third-party access <br/>圍堵並撤銷第三方存取 | I | A | R | R | I | I | R |
| Assess breach and notify regulators <br/>評估外洩並通報主管機關 | A | C | C | I | R | C | I |
| Decide on an extortion demand <br/>決定如何回應勒索要求 | A | C | C | I | R | C | I |
| Communicate with members and media <br/>與會員及媒體溝通 | A | C | I | I | C | R | I |
| Restore systems and confirm integrity <br/>還原系統並確認完整性 | I | A | C | R | I | I | C |
| Post-incident review and remediation <br/>事後檢討與改善 | I | A | R | C | C | C | C |

R = Responsible (does the work), A = Accountable (single role that signs off), C = Consulted, I = Informed.

R = 執行者，A = 負責核定的唯一角色，C = 諮詢對象，I = 知會對象。

<br/>

---------

<h2 id="s7">7. Communications｜溝通</h2>

| Audience (對象) | Content (內容) | Trigger and Cadence (時機與頻率) | Owner (負責人) |
| --- | --- | --- | --- |
| CEO and Board <br/>執行長與董事會 | Known impact, open questions, containment status and decisions needed <br/>已知影響、待釐清事項、圍堵狀態與待決事項 | At P1 declaration, then every 2 hours until contained; daily after <br/>宣告 P1 時，之後圍堵前每 2 小時一次；其後每日一次 | CIO <br/>資訊長 |
| Technology and business owners <br/>技術與業務負責人 | Affected services, approved actions, change freeze, workarounds <br/>受影響服務、核准行動、變更凍結、替代作業 | At activation and at each scope change <br/>啟動時及每次範圍變動時 | IR Lead <br/>事件應變負責人 |
| Privacy & Legal <br/>隱私與法務 | Data types, affected people, awareness time, evidence held <br/>資料類型、受影響對象、知悉時間、已保全證據 | Immediately when member or health data may be involved <br/>可能涉及會員或健康資料時立即通知 | IR Lead <br/>事件應變負責人 |
| APRA | Material information security incident notice <br/>重大資訊安全事件通報 | Within 72 hours of awareness ([CPS 234](https://www.apra.gov.au/standards/cps-234)) <br/>知悉後 72 小時內 (CPS 234) | Privacy & Legal <br/>隱私與法務 |
| OAIC and affected members <br/>OAIC 與受影響會員 | Eligible data breach statement and steps members can take <br/>應通報資料外洩聲明與會員可採取的措施 | As soon as practicable after reasonable grounds are reached <br/>有合理理由相信後儘速通知 | Privacy & Legal; Communications <br/>隱私與法務；公關溝通 |
| [ASD's ACSC](https://www.cyber.gov.au/report-a-cyber-security-incident) <br/>ASD 轄下 ACSC | SOCI cyber security incident report; ransomware payment report if a payment is made <br/>SOCI 網路安全事件通報；如有支付贖金則提交贖金支付通報 | Within 12 hours of awareness for a significant impact on availability, otherwise within 72 hours ([SOCI Act ss 30BC-30BD](https://www.legislation.gov.au/C2018A00029/latest/text)); within 72 hours of any payment ([Cyber Security Act 2024, Part 3](https://www.legislation.gov.au/C2024A00098/latest/text)) <br/>對可用性造成重大衝擊者於知悉後 12 小時內，其他於 72 小時內；支付贖金後 72 小時內 | Privacy & Legal <br/>隱私與法務 |
| AFP | Extortion contact, indicators, preserved evidence <br/>勒索聯繫、入侵指標、已保全證據 | On extortion contact or confirmed criminal activity <br/>收到勒索聯繫或確認犯罪活動時 | Privacy & Legal <br/>隱私與法務 |
| Third-party providers <br/>第三方服務商 | Access suspension, evidence requests and deadlines <br/>存取暫停、證據要求與期限 | When a provider account or system is involved <br/>涉及服務商帳號或系統時 | Third-Party Manager <br/>第三方管理窗口 |
| Media and investors <br/>媒體與投資人 | Approved statements only; no speculation or investigative detail <br/>僅限核准的聲明；不臆測、不揭露調查細節 | When disclosure is required or the incident becomes public <br/>須公開揭露或事件已公開時 | Communications; CEO <br/>公關溝通；執行長 |

During a P1 incident, the response team uses an out-of-band channel, because an attacker with network access may be able to read corporate email and chat. Provider requests are verified by calling a known number, never by replying to the message or account in question.

P1 事件期間，應變團隊使用帶外溝通管道，因為取得網路存取權的攻擊者可能讀得到公司郵件與即時通訊。服務商的請求一律以已知電話號碼回撥查證，不得直接回覆可疑訊息或帳號。

<br/>

---------

<h2 id="s8">8. Plan and Prepare｜規劃與準備</h2>

* Keep an inventory of member, claims and former-customer data, with an owner for each data set<br/>
維護會員、理賠與前客戶資料清冊，並為每個資料集指定負責人

* Enforce phishing-resistant MFA on all remote and privileged access, including third-party providers<br/>
所有遠端與特權存取 (包括第三方服務商) 強制使用抗釣魚 MFA

* Give provider administrators just-in-time access from managed devices only<br/>
服務商管理員僅能透過受管理裝置取得即時權限

* Maintain playbooks for extortion, data breach and phishing, and a Board-approved ransom policy<br/>
維護勒索、資料外洩與釣魚應變劇本，以及董事會核准的贖金政策

* Keep current contact lists for APRA, the OAIC, ASD's ACSC, the AFP and every provider<br/>
維護 APRA、OAIC、ASD 轄下 ACSC、AFP 及所有服務商的最新聯絡清單

* Pre-approve notification templates and an out-of-band communication channel<br/>
預先核准通報範本與帶外溝通管道

<br/>

---------

<h2 id="s9">9. Detect and Report｜偵測與通報</h2>

* EDR, SIEM and identity alerts go to a staffed queue with triage times from Section 5, never to a shared mailbox<br/>
EDR、SIEM 與身分告警送入依第 5 節分級時限處理的值班佇列，不得送至共用信箱

* The managed security provider escalates under the matrix in its contract; missed triage times are reported monthly<br/>
委外資安服務商依合約中的升級矩陣升級；逾時未分級的告警每月提報

* Alerts on privileged or provider accounts from a new device or location are rated at least P3 and verified out-of-band<br/>
特權或服務商帳號自新裝置或新地點登入的告警至少評為 P3，並以帶外管道查證

* Any staff member who suspects an incident reports it to the IR Lead<br/>
任何員工懷疑發生事件時，皆應通報事件應變負責人

<br/>

---------

<h2 id="s10">10. Assess and Decide｜評估與決策</h2>

The IR Lead decides whether an event is an incident, sets its severity and, for P1 and P2, declares the incident with the CIO. The declaration time is recorded because it starts the SOCI, APRA and NDB clocks. Every decision record separates what is confirmed, what is assumed and what is still unknown.

事件應變負責人判定事件是否構成資安事件並設定嚴重度；P1 與 P2 事件則與資訊長共同宣告。宣告時間必須記錄，因為它啟動 SOCI、APRA 與 NDB 的計時。每份決策紀錄都要區分已確認、假設與仍未知的事項。

<br/>

---------

<h2 id="s11">11. Contain｜圍堵</h2>

| Action (行動) | Evidence that it worked (生效證據) |
| --- | --- |
| Disable compromised and provider accounts <br/>停用遭入侵帳號與服務商帳號 | Sign-in attempt with the account is denied <br/>以該帳號嘗試登入遭拒 |
| Revoke VPN sessions and tokens <br/>撤銷 VPN 工作階段與權杖 | No active session remains for the account in VPN and identity logs <br/>VPN 與身分紀錄中該帳號已無作用中的工作階段 |
| Isolate affected hosts <br/>隔離受影響主機 | EDR shows the host isolated; no new connections in firewall logs <br/>EDR 顯示主機已隔離；防火牆紀錄無新連線 |
| Block outbound data channels <br/>封鎖資料外傳管道 | Egress monitoring shows no further transfers from the affected segment <br/>外傳監控顯示受影響區段已無後續傳輸 |
| Preserve evidence <br/>保全證據 | Memory and disk images hashed and logged in the evidence register <br/>記憶體與磁碟映像已計算雜湊值並登錄於證據清冊 |

Containment is complete only when every action has evidence that it took effect, not when the request is sent. If harmful activity continues, the incident returns to active response and the scope is reassessed.

只有在每項行動都有已生效的證據時，圍堵才算完成，而不是送出請求就算完成。若有害活動仍在持續，事件即回到應變階段並重新評估範圍。

<br/>

---------

<h2 id="s12">12. Eradicate｜根除</h2>

* Remove attacker tools and persistence, and rebuild hosts where integrity cannot be confirmed<br/>
移除攻擊者工具與持續性機制；無法確認完整性的主機一律重建

* Reset privileged and service account credentials used on affected hosts<br/>
重設受影響主機上使用過的特權與服務帳號憑證

* Hunt across other hosts for the same account, tools and connections<br/>
於其他主機搜尋相同帳號、工具與連線

* Replace shared provider credentials with named, time-limited access<br/>
以具名、限時的存取權取代服務商共用憑證

Systems are not restored while attacker access may remain.

攻擊者存取可能仍存在時，不得還原系統。

<br/>

---------

<h2 id="s13">13. Recover｜復原</h2>

Systems are restored from clean images within the recovery time objectives set by the business impact analysis. Recovery is accepted only when all of the following are met:

系統須於業務衝擊分析訂定的復原時間目標 (RTO) 內，以乾淨映像還原。只有在下列條件全部符合時，復原才算完成：

* Trusted source: images, configuration and admin accounts used for the restore are verified clean<br/>
可信來源：還原所用的映像、組態與管理帳號皆確認乾淨

* Business function: the business owner confirms member and claims services work as expected<br/>
業務功能：業務負責人確認會員與理賠服務正常運作

* Old access denied: a controlled test shows the attacker's former route no longer works<br/>
舊存取路徑已失效：受控測試證明攻擊者原本的存取路徑已無法使用

* Monitoring in place: alerts for the affected systems reach the staffed queue<br/>
監控就緒：受影響系統的告警可送達值班佇列

* Exceptions owned: any open limitation has an owner, a deadline and a recorded risk acceptance<br/>
例外有人負責：所有未解決的限制皆有負責人、期限與風險接受紀錄

Affected systems remain under enhanced monitoring for at least 7 days after recovery is accepted.

復原完成後，受影響系統至少持續加強監控 7 天。

<br/>

---------

<h2 id="s14">14. Notify Regulators and Individuals｜通報主管機關與當事人</h2>

* ASD's ACSC: report a cyber security incident within 12 hours of awareness if it has a significant impact on the availability of a critical asset, or within 72 hours if it has a relevant impact, including on the confidentiality of member data ([SOCI Act ss 30BC-30BD](https://www.legislation.gov.au/C2018A00029/latest/text)); an oral report must be followed by a written report within 84 hours or 48 hours respectively<br/>
ASD 轄下 ACSC：網路安全事件若對關鍵資產的可用性造成重大衝擊，須於知悉後 12 小時內通報；若造成相關衝擊 (包括會員資料的機密性)，則須於 72 小時內通報 (SOCI 法第 30BC 至 30BD 條)；口頭通報後須分別於 84 小時或 48 小時內補交書面報告

* APRA: notify a material information security incident within 72 hours of becoming aware of it ([CPS 234, paragraph 35](https://www.apra.gov.au/standards/cps-234))<br/>
APRA：知悉重大資訊安全事件後 72 小時內通報 (CPS 234 第 35 段)

* NDB scheme: if an eligible data breach is suspected, complete an assessment within 30 days ([Privacy Act 1988, s 26WH](https://www.legislation.gov.au/C2004A03712/latest/text))<br/>
NDB 制度：懷疑發生應通報資料外洩時，須於 30 天內完成評估 (1988 年隱私法第 26WH 條)

* Once there are reasonable grounds to believe an eligible data breach has occurred, notify the OAIC and affected individuals as soon as practicable ([ss 26WK-26WL](https://www.legislation.gov.au/C2004A03712/latest/text))<br/>
有合理理由相信已發生應通報資料外洩時，須儘速通知 OAIC 與受影響個人 (第 26WK 至 26WL 條)

* Ransomware payment: if a ransom or extortion payment is made by or on behalf of Coralbay, report it to ASD within 72 hours of the payment or of becoming aware of it ([Cyber Security Act 2024, Part 3](https://www.legislation.gov.au/C2024A00098/latest/text)); reporting does not imply approval to pay, which stays with the CEO under the Board-approved ransom policy<br/>
勒索贖金支付：Coralbay 或他人代其支付贖金或勒索款項時，須於支付或知悉後 72 小時內向 ASD 通報 (2024 年網路安全法第 3 部)；通報義務不代表核准支付，支付決策仍由執行長依董事會核准的贖金政策決定

* Record the awareness time, the decision, its rationale and proof of submission for every notification decision<br/>
每項通報決策都須記錄知悉時間、決策內容、理由與送件證明

<br/>

---------

<h2 id="s15">15. Learn Lessons｜經驗學習</h2>

A post-incident review is held within 10 business days of closure. It identifies which assumption failed first, what evidence changed decisions and what the team could not observe. Each remediation action has an owner, a priority and a test that proves it works; an action is not closed when a document is merely updated.

事件結案後 10 個工作天內舉行事後檢討，找出最先失效的假設、改變決策的證據，以及團隊無法觀察到的部分。每項改善行動都有負責人、優先順序，以及證明其有效的測試；僅更新文件不代表行動完成。

<b>Closure Checklist｜結案檢查表</b>

* Scope separates confirmed impact, assessed exposure and unexamined systems<br/>
範圍紀錄區分已確認影響、評估暴露與尚未檢查的系統

* Containment and eradication have evidence that they took effect<br/>
圍堵與根除皆有已生效的證據

* All recovery acceptance criteria in Section 13 are met<br/>
第 13 節的復原驗收條件全部符合

* Every notification decision is recorded with its rationale<br/>
每項通報決策皆已記錄並附理由

* Evidence integrity and custody records are complete<br/>
證據完整性與保管紀錄齊全

* Residual risks have owners and either a remediation deadline or a recorded acceptance<br/>
殘餘風險皆有負責人，並有改善期限或風險接受紀錄

<br/>

---------

<h2 id="s16">16. Testing and Maintenance｜測試與維護</h2>

The plan is tested by tabletop exercise twice a year and reviewed every year and after every P1 incident or exercise. Each exercise tests both a path where the response succeeds and a path where it fails, so that notification, extortion and member support steps are also exercised.

本計畫每半年以桌上演練測試一次，並每年及每次 P1 事件或演練後審查。每次演練都同時測試應變成功與失敗的路徑，讓通報、勒索應變與會員支援步驟也能經過演練。

<br/>

---------

<h2 id="s17">17. Basis of Response Times｜回應時間的依據</h2>

| Time (時間) | Basis Type (依據類型) | Basis (依據) |
| --- | --- | --- |
| ACSC report within 12 or 72 hours <br/>12 或 72 小時內通報 ACSC | Regulatory <br/>法規要求 | [SOCI Act ss 30BC-30BD](https://www.legislation.gov.au/C2018A00029/latest/text); applies because Coralbay's total assets are assumed to exceed AUD 500 million <br/>SOCI 法第 30BC 至 30BD 條；因假設 Coralbay 總資產超過 5 億澳幣而適用 |
| Ransomware payment report within 72 hours <br/>72 小時內提交贖金支付通報 | Regulatory <br/>法規要求 | [Cyber Security Act 2024, Part 3](https://www.legislation.gov.au/C2024A00098/latest/text) <br/>2024 年網路安全法第 3 部 |
| APRA notice within 72 hours <br/>72 小時內通報 APRA | Regulatory <br/>法規要求 | [CPS 234, paragraph 35](https://www.apra.gov.au/standards/cps-234) <br/>CPS 234 第 35 段 |
| NDB assessment within 30 days <br/>30 天內完成 NDB 評估 | Regulatory <br/>法規要求 | [Privacy Act 1988, s 26WH](https://www.legislation.gov.au/C2004A03712/latest/text) <br/>1988 年隱私法第 26WH 條 |
| P1 triage 1 hour, containment 4 hours <br/>P1 分級 1 小時、圍堵 4 小時 | Assumption <br/>假設 | Containment must finish well inside the APRA window and before extraction at scale; in the case reference, bulk extraction began about one day after the first EDR alerts (alleged) <br/>圍堵須遠早於 APRA 期限完成，並早於大規模竊取；個案參考中大量竊取約於首批 EDR 告警後一天開始 (指控) |
| P2 triage 4 hours, containment 24 hours <br/>P2 分級 4 小時、圍堵 24 小時 | Assumption <br/>假設 | Resolved within one business day so a P2 can be raised to P1 before the next stage of an intrusion <br/>於一個工作天內處理，以便在入侵進入下一階段前升級為 P1 |
| P3 and P4 times <br/>P3 與 P4 時限 | Assumption <br/>假設 | Verified within normal working hours <br/>於正常工作時間內查證 |
| Board updates every 2 hours during P1 <br/>P1 期間每 2 小時向董事會更新 | Assumption <br/>假設 | Aligned with the P1 containment window so the Board sees each containment decision <br/>配合 P1 圍堵時限，使董事會掌握每項圍堵決策 |
| Enhanced monitoring 7 days <br/>加強監控 7 天 | Assumption <br/>假設 | Covers at least one full weekly business cycle after recovery <br/>涵蓋復原後至少一個完整的每週業務循環 |
| Post-incident review within 10 business days <br/>10 個工作天內完成事後檢討 | Assumption <br/>假設 | Lessons are captured while evidence and recollection are fresh <br/>趁證據與記憶仍清晰時整理經驗 |
| Recovery within RTOs <br/>於 RTO 內復原 | Assumption <br/>假設 | RTO values come from a business impact analysis outside this plan <br/>RTO 數值取自本計畫範圍外的業務衝擊分析 |

<br/>

---------

<h2 id="reference">Reference｜參考</h2>

* [APRA] [Prudential Standard CPS 234 Information Security](https://www.apra.gov.au/standards/cps-234)<br/>
* [Federal Register of Legislation] [Privacy Act 1988](https://www.legislation.gov.au/C2004A03712/latest/text)<br/>
* [OAIC] [Notifiable data breaches](https://www.oaic.gov.au/privacy/notifiable-data-breaches)<br/>
* [Federal Register of Legislation] [Security of Critical Infrastructure Act 2018](https://www.legislation.gov.au/C2018A00029/latest/text)<br/>
* [CISC] [Notification of Cyber Security Incidents guidance](https://www.cisc.gov.au/resources-subsite/Documents/ncsi-guidance.pdf)<br/>
* [Federal Register of Legislation] [Cyber Security Act 2024](https://www.legislation.gov.au/C2024A00098/latest/text)<br/>
* [Home Affairs] [Ransomware payment reporting factsheet](https://www.homeaffairs.gov.au/cyber-security-subsite/files/factsheet-ransomware-payment-reporting.pdf)<br/>
* [ASD's ACSC] [Report a cyber security incident](https://www.cyber.gov.au/report-a-cyber-security-incident)<br/>
* [ISO] [ISO/IEC 27035-1:2023 Information security incident management, Part 1: Principles and process](https://www.iso.org/standard/78973.html)<br/>
* [NIST] [SP 800-61 Rev. 3 Incident Response Recommendations and Considerations for Cybersecurity Risk Management](https://doi.org/10.6028/NIST.SP.800-61r3)<br/>
* [NIST] [The NIST Cybersecurity Framework (CSF) 2.0](https://doi.org/10.6028/NIST.CSWP.29)<br/>
<br/>

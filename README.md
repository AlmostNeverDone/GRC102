# Coralbay Health Cyber Incident Response <br/>and Operational Resilience Plan

Coralbay Health 網路事件應變與營運韌性計畫

<br/>

---------

<h2 id="document-control">Document Control｜文件管控</h2>

| Item <br/>項目 | Detail <br/>內容 |
| --- | --- |
| Version <br/>版本 | 1.1 |
| Owner <br/>負責人 | CIO <br/>資訊長 |
| Approved by <br/>核准人 | CEO <br/>執行長 |
| Review cycle <br/>審查週期 | Every year, and after every P1 incident or exercise <br/>每年一次，以及每次 P1 事件或演練後 |
| Classification <br/>機密等級 | Internal <br/>內部使用 |
| Framework <br/>框架 | [ISO/IEC 27035-1:2023](https://www.iso.org/standard/78973.html), cross-referenced to [NIST SP 800-61 Rev. 3](https://doi.org/10.6028/NIST.SP.800-61r3) and [NIST CSF 2.0](https://doi.org/10.6028/NIST.CSWP.29) <br/>ISO/IEC 27035-1:2023，並對照 NIST SP 800-61 Rev. 3 與 NIST CSF 2.0 |
| Regulatory basis <br/>法規依據 | [APRA CPS 234](https://www.apra.gov.au/standards/cps-234), [APRA CPS 230](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf), [Privacy Act 1988](https://www.legislation.gov.au/C2004A03712/latest/text) (NDB scheme), [SOCI Act 2018](https://www.legislation.gov.au/C2018A00029/latest/text) Part 2B, [Cyber Security Act 2024](https://www.legislation.gov.au/C2024A00098/latest/text) Part 3 <br/>APRA CPS 234、APRA CPS 230、1988 年隱私法 (NDB 制度)、2018 年 SOCI 法第 2B 部、2024 年網路安全法第 3 部 |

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
17. [Operational Resilience (CPS 230)｜營運韌性 (CPS 230)](#s17)
18. [Basis of Response Times｜回應時間的依據](#s18)
19. [Reference｜參考](#reference)

<br/>

---------

<h2 id="s1">1. Purpose｜目的</h2>

This plan sets out how Coralbay limits harm to members and restores normal operations when an information security incident occurs, while meeting its obligations under APRA [Prudential Standard CPS 234](https://www.apra.gov.au/standards/cps-234) and the [Notifiable Data Breaches (NDB) scheme](https://www.oaic.gov.au/privacy/notifiable-data-breaches) in the [Privacy Act 1988](https://www.legislation.gov.au/C2004A03712/latest/text). Because Coralbay's systems are critical infrastructure assets, the plan also meets the cyber incident reporting duty in Part 2B of the [Security of Critical Infrastructure Act 2018](https://www.legislation.gov.au/C2018A00029/latest/text) (SOCI Act) and the ransomware payment reporting duty in Part 3 of the [Cyber Security Act 2024](https://www.legislation.gov.au/C2024A00098/latest/text). Section 17 extends the plan to disruptions that are not security incidents, such as the failure of a material service provider, as required by APRA [Prudential Standard CPS 230](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf).

本計畫說明 Coralbay 發生資訊安全事件時，如何降低對會員的傷害並恢復正常營運，同時履行 APRA 審慎標準 CPS 234 與《1988 年隱私法》資料外洩通報 (NDB) 制度的義務。由於 Coralbay 的系統屬於關鍵基礎設施資產，本計畫亦履行《2018 年關鍵基礎設施安全法》(SOCI 法) 第 2B 部的網路事件通報義務，以及《2024 年網路安全法》第 3 部的勒索贖金支付通報義務。第 17 節依 APRA 審慎標準 CPS 230，將本計畫延伸至非資安事件造成的中斷，例如重大服務提供者失效。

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

The second objective is to keep claims processing and member services within their tolerance levels (Section 17) during any disruption, including one caused by a service provider rather than an attacker.

第二個目標是在任何中斷期間 (包括由服務商而非攻擊者造成的中斷)，將理賠處理與會員服務維持在容忍度內 (第 17 節)。

<br/>

---------

<h2 id="s4">4. Plan Structure｜計畫架構</h2>

| ISO/IEC 27035-1 Phase <br/>ISO/IEC 27035-1 階段 | Plan Section <br/>計畫章節 | NIST CSF 2.0 Function <br/>NIST CSF 2.0 功能 |
| --- | --- | --- |
| Plan and prepare <br/>規劃與準備 | 5-8, 17-18 | Govern, Identify, Protect <br/>治理、識別、保護 |
| Detect and report <br/>偵測與通報 | 9 | Detect <br/>偵測 |
| Assess and decide <br/>評估與決策 | 10 | Detect, Respond <br/>偵測、回應 |
| Respond <br/>回應 | 11-14; business continuity in 17 <br/>11-14；營運持續見第 17 節 | Respond, Recover <br/>回應、復原 |
| Learn lessons <br/>經驗學習 | 15-16 | Identify (Improvement) <br/>識別 (改善) |

<br/>

---------

<h2 id="s5">5. Severity Levels｜嚴重度分級</h2>

| Level <br/>等級 | Definition <br/>定義 | Triage <br/>分級時限 | Containment <br/>圍堵時限 | Escalation <br/>升級對象 |
| --- | --- | --- | --- | --- |
| P1 <br/>Critical <br/>重大 | Confirmed or likely compromise of privileged access to systems holding member data; active data extraction; extortion; a disruption expected to take a critical operation outside its tolerance level (Section 17) <br/>確認或可能遭入侵的特權存取，且涉及存放會員資料的系統；正在進行的資料竊取；勒索；預期將使關鍵營運超出容忍度的中斷 (第 17 節) | 1 hour <br/>1 小時 | 4 hours <br/>4 小時 | CIO immediately; CEO and Privacy & Legal within 2 hours <br/>立即通知資訊長；2 小時內通知執行長與隱私與法務 |
| P2 <br/>High <br/>高 | Suspicious privileged or remote access not yet confirmed <br/>尚未確認的可疑特權或遠端存取 | 4 hours <br/>4 小時 | 24 hours <br/>24 小時 | IR Lead and CIO <br/>事件應變負責人與資訊長 |
| P3 <br/>Medium <br/>中 | Single anomalous event with no evidence of access to member data <br/>單一異常事件，且無存取會員資料的跡象 | 1 business day <br/>1 個工作天 | 3 business days <br/>3 個工作天 | IR Lead; Third-Party Manager if a provider account is involved <br/>事件應變負責人；涉及服務商帳號時通知第三方管理窗口 |
| P4 <br/>Low <br/>低 | Blocked attempt or policy breach with no impact <br/>已阻擋的嘗試或無影響的政策違規 | 3 business days <br/>3 個工作天 | Not required <br/>無須圍堵 | Handled as a service request <br/>以服務請求處理 |

Severity can be raised at any time as evidence changes. Severity sets the response pace; it does not decide whether a notification is required, which is assessed separately in Section 14. The basis for each response time is recorded in Section 18.

嚴重度可隨證據變化隨時升級。嚴重度決定應變的節奏，但不決定是否需要通報；通報與否另於第 14 節評估。各回應時間的依據記錄於第 18 節。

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

* Privacy & Legal: assesses notification obligations and liaises with APRA, the OAIC, ASD's ACSC and law enforcement<br/>
隱私與法務：評估通報義務，並與 APRA、OAIC、ASD 轄下 ACSC 及執法機關聯繫

* Communications: prepares messages to members, investors and media<br/>
公關溝通：準備對會員、投資人與媒體的訊息

* Third-Party Manager: revokes and verifies provider access, and requests evidence from providers<br/>
第三方管理窗口：撤銷與查證服務商存取權，並向服務商索取證據

| Activity <br/>活動 | CEO <br/>執行長 | CIO <br/>資訊長 | IR Lead <br/>事件應變負責人 | IT Ops <br/>資訊維運 | Privacy & Legal <br/>隱私與法務 | Comms <br/>公關溝通 | Third-Party Mgr <br/>第三方管理窗口 |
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

| Audience <br/>對象 | Content <br/>內容 | Trigger and Cadence <br/>時機與頻率 | Owner <br/>負責人 |
| --- | --- | --- | --- |
| CEO and Board <br/>執行長與董事會 | Known impact, open questions, containment status and decisions needed <br/>已知影響、待釐清事項、圍堵狀態與待決事項 | At P1 declaration, then every 2 hours until contained; daily after. Any failure to meet a tolerance level is reported with a remediation plan ([CPS 230, paragraph 40](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf)) <br/>宣告 P1 時，之後圍堵前每 2 小時一次；其後每日一次。未達容忍度時，須連同改善計畫一併報告 (CPS 230 第 40 段) | CIO <br/>資訊長 |
| Technology and business owners <br/>技術與業務負責人 | Affected services, approved actions, change freeze, workarounds <br/>受影響服務、核准行動、變更凍結、替代作業 | At activation and at each scope change <br/>啟動時及每次範圍變動時 | IR Lead <br/>事件應變負責人 |
| Privacy & Legal <br/>隱私與法務 | Data types, affected people, awareness time, evidence held <br/>資料類型、受影響對象、知悉時間、已保全證據 | Immediately when member or health data may be involved <br/>可能涉及會員或健康資料時立即通知 | IR Lead <br/>事件應變負責人 |
| APRA | Material information security incident notice; operational risk incident and tolerance breach notices <br/>重大資訊安全事件通報；作業風險事件與超出容忍度通報 | Within 72 hours of awareness ([CPS 234](https://www.apra.gov.au/standards/cps-234)); within 72 hours of awareness for a material operational risk incident not already reported under CPS 234 ([CPS 230, paragraph 32](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf)); within 24 hours of a critical operation going outside tolerance ([CPS 230, paragraph 41](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf)) <br/>知悉後 72 小時內 (CPS 234)；未依 CPS 234 通報的重大作業風險事件，知悉後 72 小時內 (CPS 230 第 32 段)；關鍵營運中斷超出容忍度後 24 小時內 (CPS 230 第 41 段) | Privacy & Legal <br/>隱私與法務 |
| OAIC and affected members <br/>OAIC 與受影響會員 | Eligible data breach statement and steps members can take <br/>應通報資料外洩聲明與會員可採取的措施 | As soon as practicable after reasonable grounds are reached <br/>有合理理由相信後儘速通知 | Privacy & Legal; Communications <br/>隱私與法務；公關溝通 |
| [ASD's ACSC](https://www.cyber.gov.au/report-a-cyber-security-incident) <br/>ASD 轄下 ACSC | SOCI cyber security incident report; ransomware payment report if a payment is made <br/>SOCI 網路安全事件通報；如有支付贖金則提交贖金支付通報 | Within 12 hours of awareness for a significant impact on availability, otherwise within 72 hours ([SOCI Act ss 30BC-30BD](https://www.legislation.gov.au/C2018A00029/latest/text)); within 72 hours of a payment or of becoming aware of it ([Cyber Security Act 2024, Part 3](https://www.legislation.gov.au/C2024A00098/latest/text)) <br/>對可用性造成重大衝擊者於知悉後 12 小時內，其他於 72 小時內；支付贖金或知悉支付後 72 小時內 | Privacy & Legal <br/>隱私與法務 |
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

The IR Lead decides whether an event is an incident, sets its severity and, for P1 and P2, declares the incident with the CIO. Two times are recorded: the awareness time, when Coralbay first had information that an incident may have occurred, and the declaration time. The SOCI, APRA and CPS 230 deadlines run from awareness, and the NDB assessment period from when a breach is first suspected, so a late declaration does not extend any deadline. Every decision record separates what is confirmed, what is assumed and what is still unknown.

事件應變負責人判定事件是否構成資安事件並設定嚴重度；P1 與 P2 事件則與資訊長共同宣告。須記錄兩個時間：知悉時間 (Coralbay 首次取得可能發生事件的資訊) 與宣告時間。SOCI、APRA 與 CPS 230 的期限從知悉起算，NDB 評估期限則從首次懷疑發生外洩起算，因此延後宣告並不會延長任何期限。每份決策紀錄都要區分已確認、假設與仍未知的事項。

<br/>

---------

<h2 id="s11">11. Contain｜圍堵</h2>

| Action <br/>行動 | Evidence that it worked <br/>生效證據 |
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

Systems are restored from clean images within the tolerance levels for maximum disruption and data loss in Section 17. Recovery is accepted only when all of the following are met:

系統須於第 17 節所訂最長中斷時間與最大資料損失的容忍度內，以乾淨映像還原。只有在下列條件全部符合時，復原才算完成：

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

* APRA (operational risk incident): notify within 72 hours of becoming aware of an operational risk incident likely to have a material financial impact or a material impact on critical operations, such as a provider outage; an incident already reported under CPS 234 is not reported again ([CPS 230, paragraph 32 and footnote 11](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf))<br/>
APRA (作業風險事件)：知悉可能造成重大財務影響或重大影響關鍵營運的作業風險事件 (例如服務商中斷) 後 72 小時內通報；已依 CPS 234 通報的事件不需重複通報 (CPS 230 第 32 段及註腳 11)

* APRA (tolerance breach): notify within 24 hours after a disruption to a critical operation has gone outside its tolerance level, covering the disruption, actions taken, likely impact and expected recovery time; an expected breach activates the business continuity plan instead (Section 17) ([CPS 230, paragraph 41](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf))<br/>
APRA (超出容忍度)：關鍵營運中斷已超出容忍度後 24 小時內通報，內容須包括中斷情形、已採取行動、可能影響與預計復原時間；僅預期超出時則啟動營運持續計畫 (第 17 節) (CPS 230 第 41 段)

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

The plan is tested by tabletop exercise twice a year and reviewed every year and after every P1 incident or exercise. Each exercise tests both a path where the response succeeds and a path where it fails, so that notification, extortion and member support steps are also exercised. One exercise each year is also the annual business continuity exercise required by [CPS 230, paragraphs 42-43](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf): it covers all critical operations and includes a material service provider failure (Section 17).

本計畫每半年以桌上演練測試一次，並每年及每次 P1 事件或演練後審查。每次演練都同時測試應變成功與失敗的路徑，讓通報、勒索應變與會員支援步驟也能經過演練。每年其中一次演練同時作為 CPS 230 第 42 至 43 段要求的年度營運持續演練：涵蓋所有關鍵營運，並包括重大服務提供者失效情境 (第 17 節)。

<br/>

---------

<h2 id="s17">17. Operational Resilience (CPS 230)｜營運韌性 (CPS 230)</h2>

[APRA Prudential Standard CPS 230](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf) requires Coralbay to identify its critical operations, set tolerance levels for disruption and manage the service providers those operations depend on. This section records those decisions, so that the response in Sections 9-14 is judged by how long members can go without service, not only by notification deadlines. Guidance from [CPG 230](https://www.apra.gov.au/system/files/2026-05/Prudential%20Practice%20Guide%20CPG%20230%20-%20Operational%20Risk%20Management%20-%20clean.pdf) is used where the standard leaves the method to the entity.

APRA 審慎標準 CPS 230 要求 Coralbay 識別關鍵營運、設定中斷容忍度，並管理這些營運所仰賴的服務商。本節記錄這些決定，讓第 9 至 14 節的應變不只以通報期限衡量，也以會員可承受多久沒有服務來衡量。標準未規定做法之處，參考 CPG 230 實務指引。

<b>Critical Operations｜關鍵營運</b>

| Operation <br/>營運 | Material adverse impact if disrupted <br/>中斷時對會員的重大不利影響 | Basis <br/>依據 |
| --- | --- | --- |
| Claims processing <br/>理賠處理 | Members cannot receive hospital, medical or extras benefits, and costs fall on them at the point of care <br/>會員無法取得住院、醫療或附加險給付，費用於就醫當下轉嫁至會員 | Regulatory: minimum critical operation for insurers ([CPS 230, paragraph 35(b)](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf)) <br/>法規要求：保險業者的最低關鍵營運 (CPS 230 第 35(b) 段) |
| Member enquiries and services <br/>會員查詢與服務 | Members cannot confirm cover before treatment, update details or get support after a breach <br/>會員無法在就醫前確認保障範圍、更新資料，或在外洩後取得支援 | Regulatory: customer enquiries apply to all entities (paragraph 35(d)) <br/>法規要求：客戶查詢適用於所有機構 (第 35(d) 段) |
| Member and claims data systems <br/>會員與理賠資料系統 | Both operations above stop if these records are unavailable, lost or corrupted <br/>上述兩項營運在紀錄無法使用、遺失或毀損時都會停擺 | Regulatory: systems and infrastructure supporting critical operations (paragraph 35(d)) <br/>法規要求：支援關鍵營運的系統與基礎架構 (第 35(d) 段) |

<b>Tolerance Levels｜容忍度</b>

| Operation <br/>營運 | Maximum disruption <br/>最長中斷時間 | Maximum data loss <br/>最大資料損失 | Minimum service level <br/>最低服務水準 | Basis Type <br/>依據類型 | Basis <br/>依據 |
| --- | --- | --- | --- | --- | --- |
| Claims processing <br/>理賠處理 | 48 hours <br/>48 小時 | 1 hour <br/>1 小時 | Hospital claims processed manually; other claims queued <br/>住院理賠以人工處理；其他理賠排隊待處理 | Assumption <br/>假設 | 48 hours keeps the backlog within what staff can clear in one working day after recovery; 1 hour of claims can be re-entered from provider records; manual hospital claims protect members facing the largest bills <br/>48 小時讓積壓量維持在復原後一個工作天可消化的範圍；1 小時內的理賠可依醫療機構紀錄重新輸入；人工處理住院理賠可保護費用最高的會員 |
| Member enquiries and services <br/>會員查詢與服務 | 24 hours <br/>24 小時 | 1 hour <br/>1 小時 | Contact centre answers cover queries from read-only records; breach support line staffed <br/>客服中心以唯讀紀錄回覆保障查詢；外洩支援專線有人值守 | Assumption <br/>假設 | Members must be able to confirm hospital cover before admission, which cannot wait beyond a day <br/>會員須能在住院前確認保障範圍，無法等待超過一天 |
| Member and claims data systems <br/>會員與理賠資料系統 | 12 hours <br/>12 小時 | 15 minutes <br/>15 分鐘 | Read-only access to member records from the independent backup <br/>透過獨立備份唯讀存取會員紀錄 | Assumption <br/>假設 | Must recover before the operations it supports (24 and 48 hours), and lose less data than they can tolerate <br/>必須早於其支援的營運 (24 與 48 小時) 復原，且資料損失須小於這些營運的容忍度 |

Tolerance levels are approved by the Board ([CPS 230, paragraph 21(b)](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf)) and reviewed with this plan; any failure to meet them is reported to the Board with a remediation plan (paragraph 40). A disruption expected to exceed half of a maximum disruption period activates the business continuity plan (assumption: leaves time to switch to minimum service before tolerance is breached).

容忍度由董事會核准 (CPS 230 第 21(b) 段)，並隨本計畫一併審查；未達容忍度時，須連同改善計畫向董事會報告 (第 40 段)。預期超過最長中斷時間一半的中斷，即啟動營運持續計畫 (假設：保留在超出容忍度前切換至最低服務水準的時間)。

The order of the values is fixed before the hours. Data systems must recover before the operations that depend on them, and member enquiries before claims, because a member who cannot confirm cover may not be admitted to hospital. The exact hours are starting values set from member harm, not measured capacity; a business impact analysis with claim volumes and staff capacity would replace them, and any change must keep this order.

容忍度先決定順序，再決定時數。資料系統必須早於仰賴它的營運復原；會員查詢必須早於理賠復原，因為無法確認保障範圍的會員可能無法住院。確切時數是依會員所受傷害訂出的初始值，而非實際量測的處理能力；之後應以包含理賠量與人力的業務衝擊分析取代，且任何調整都須維持這個順序。

<b>Material Service Providers｜重大服務提供者</b>

| Provider <br/>服務商 | Service <br/>服務內容 | Critical operations supported <br/>支援的關鍵營運 | Main risk <br/>主要風險 | Owner <br/>負責人 |
| --- | --- | --- | --- | --- |
| Third-party IT provider <br/>第三方 IT 服務商 | Infrastructure, application support and privileged administration <br/>基礎架構、應用程式支援與特權管理 | All three <br/>全部三項 | Stolen provider credentials, as alleged in the case reference; provider outage <br/>服務商憑證遭竊 (個案參考中的指控)；服務商中斷 | Third-Party Manager <br/>第三方管理窗口 |
| Managed security provider <br/>委外資安服務商 | 24/7 monitoring, EDR and SIEM alert triage <br/>全天候監控、EDR 與 SIEM 告警分級 | Data systems, and through them all three <br/>資料系統，並間接支援全部三項 | Alerts not triaged or escalated, as alleged in the case reference; loss of monitoring if the provider fails <br/>告警未分級或升級 (個案參考中的指控)；服務商失效時監控中斷 | CIO <br/>資訊長 |

Both are material because Coralbay relies on them for critical operations, and core technology services are a minimum material category for all entities ([CPS 230, paragraphs 48-49](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf)).

兩家服務商皆屬重大服務提供者，因為 Coralbay 仰賴其執行關鍵營運，且核心技術服務是所有機構的最低重大類別 (CPS 230 第 48 至 49 段)。

<b>Service Provider Requirements｜服務商管理要求</b>

* Formal agreement: a legally binding agreement covering service levels, data ownership and control, audit access, notice of sub-contracting, termination rights and APRA access ([CPS 230, paragraphs 53-54](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf)); Coralbay also requires providers to report security incidents to it promptly (Coralbay requirement, not listed in paragraph 53)<br/>
正式協議：具法律約束力的協議，涵蓋服務水準、資料所有權與控制、稽核權、轉包通報、終止權與 APRA 存取權 (CPS 230 第 53 至 54 段)；Coralbay 另要求服務商及時通報資安事件 (Coralbay 自訂要求，未列於第 53 段)

* Ongoing monitoring: senior management receives reporting on performance against service levels, control effectiveness and compliance with the agreement ([paragraph 59](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf)); missed escalation times are reported monthly (Section 9)<br/>
持續監控：高階管理層定期收到服務水準達成情形、控制有效性與協議遵循情形的報告 (第 59 段)；逾時未升級的告警每月提報 (第 9 節)

* Exit and substitution: each provider has an exit plan with a pre-assessed alternative, and credentials and runbooks that can be handed over ([paragraph 55](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf) requires an orderly exit to be possible)<br/>
退場與替代：每家服務商皆有退場計畫，包含預先評估的替代方案，以及可移交的憑證與作業手冊 (第 55 段要求須能有序退場)

* APRA notices: the register of material service providers is submitted to APRA every year ([paragraph 50](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf)), and APRA is notified within 20 business days after entering into or materially changing an agreement that supports a critical operation ([paragraph 60(a)](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf))<br/>
APRA 通報：每年向 APRA 提交重大服務提供者登錄表 (第 50 段)；簽訂或重大變更支援關鍵營運的服務合約後，20 個工作天內通報 APRA (第 60(a) 段)

* Independent backups: member and claims data is copied to a separate account under credentials that neither provider can use to change or delete it (Coralbay control informed by GRC101, not a specific CPS 230 requirement)<br/>
獨立備份：會員與理賠資料備份至獨立帳號，且兩家服務商的憑證皆無法修改或刪除 (Coralbay 參考 GRC101 訂定的控制，並非 CPS 230 的具體要求)

<b>Link to Business Continuity｜與營運持續的連結</b>

When a material service provider fails, the business continuity plan moves each critical operation to its minimum service level, restores the data systems from the independent backup and starts the exit plan for that provider. A provider failure likely to have a material impact on critical operations is notified to APRA within 72 hours of awareness ([CPS 230, paragraph 32](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf)), even before any tolerance is breached; if an operation does go outside tolerance, APRA is notified within 24 hours ([paragraph 41](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf)) (Section 14). The plan is tested in an annual business continuity exercise that covers all critical operations and includes severe but plausible scenarios such as a material service provider failure ([paragraphs 42-43](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf)). The contingency branch of the tabletop exercise already tests member support after data is lost; a provider-failure branch is added to the next annual exercise.

重大服務提供者失效時，營運持續計畫將每項關鍵營運切換至最低服務水準，從獨立備份還原資料系統，並啟動該服務商的退場計畫。可能重大影響關鍵營運的服務商失效，即使尚未超出容忍度，也須於知悉後 72 小時內通報 APRA (CPS 230 第 32 段)；營運一旦超出容忍度，須於 24 小時內通報 APRA (第 41 段) (第 14 節)。本計畫每年以涵蓋所有關鍵營運的營運持續演練測試，並包括嚴重但可能發生的情境，例如重大服務提供者失效 (第 42 至 43 段)。桌上演練的應變分支已測試資料遭竊後的會員支援；服務商失效分支則納入下一次年度演練。

<b>What If: A Provider Fails Like Code Spaces｜假設情境：服務商像 Code Spaces 一樣失效</b>

In 2014, Code Spaces lost its production data, backups and machine configurations within about twelve hours of an attacker gaining access to its AWS console ([GRC101](https://github.com/AlmostNeverDone/GRC101)). Code Spaces was not regulated by APRA and is used here only as a scenario. If Coralbay's IT provider failed in the same way, the data systems could stay within their 12-hour tolerance only if the independent backup sits outside the provider's reach; GRC101's central finding was that backups held in the same account as production are deleted with it. Claims could continue at their minimum service level through manual hospital claims. What remains is dependence on a single provider, which GRC101 kept as an accepted Medium residual risk with a named owner and quarterly review; Coralbay records it the same way, as risk P-07 in the risk assessment.

2014 年，攻擊者取得 Code Spaces 的 AWS 主控台存取權後，約十二小時內刪除了其正式環境資料、備份與主機設定 (GRC101)。Code Spaces 不受 APRA 監管，此處僅作為情境參考。若 Coralbay 的 IT 服務商以相同方式失效，資料系統只有在獨立備份位於服務商無法觸及之處時，才能維持在 12 小時的容忍度內；GRC101 的核心發現正是：與正式環境存放於同一帳號的備份會隨之遭到刪除。理賠可透過人工處理住院理賠，維持最低服務水準。剩下的是對單一服務商的依賴；GRC101 將此列為已接受的中度殘餘風險，由具名負責人每季審查，Coralbay 也比照記錄為風險評估中的 P-07。

<br/>

---------

<h2 id="s18">18. Basis of Response Times｜回應時間的依據</h2>

| Time <br/>時間 | Basis Type <br/>依據類型 | Basis <br/>依據 |
| --- | --- | --- |
| ACSC report within 12 or 72 hours <br/>12 或 72 小時內通報 ACSC | Regulatory <br/>法規要求 | [SOCI Act ss 30BC-30BD](https://www.legislation.gov.au/C2018A00029/latest/text); applies because Coralbay's total assets are assumed to exceed AUD 500 million <br/>SOCI 法第 30BC 至 30BD 條；因假設 Coralbay 總資產超過 5 億澳幣而適用 |
| Ransomware payment report within 72 hours <br/>72 小時內提交贖金支付通報 | Regulatory <br/>法規要求 | [Cyber Security Act 2024, Part 3](https://www.legislation.gov.au/C2024A00098/latest/text) <br/>2024 年網路安全法第 3 部 |
| APRA notice within 72 hours of a material operational risk incident <br/>重大作業風險事件 72 小時內通報 APRA | Regulatory <br/>法規要求 | [CPS 230, paragraph 32](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf) <br/>CPS 230 第 32 段 |
| APRA notice within 24 hours of a tolerance breach <br/>超出容忍度後 24 小時內通報 APRA | Regulatory <br/>法規要求 | [CPS 230, paragraph 41](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf) <br/>CPS 230 第 41 段 |
| Critical operation tolerance levels, used as recovery targets in Section 13 <br/>關鍵營運容忍度 (第 13 節的復原目標) | Assumption <br/>假設 | Derivation recorded in Section 17; a business impact analysis would replace the hours <br/>推算方式記錄於第 17 節；時數之後應以業務衝擊分析取代 |
| APRA notice within 72 hours <br/>72 小時內通報 APRA | Regulatory <br/>法規要求 | [CPS 234, paragraph 35](https://www.apra.gov.au/standards/cps-234) <br/>CPS 234 第 35 段 |
| NDB assessment within 30 days <br/>30 天內完成 NDB 評估 | Regulatory <br/>法規要求 | [Privacy Act 1988, s 26WH](https://www.legislation.gov.au/C2004A03712/latest/text) <br/>1988 年隱私法第 26WH 條 |
| P1 triage 1 hour, containment 4 hours <br/>P1 分級 1 小時、圍堵 4 小時 | Assumption <br/>假設 | Containment must finish well inside the APRA window and before extraction at scale; in the case reference, bulk extraction began about one day after the first EDR alerts (alleged) <br/>圍堵須遠早於 APRA 期限完成，並早於大規模竊取；個案參考中大量竊取約於首批 EDR 告警後一天開始 (指控) |
| P2 triage 4 hours, containment 24 hours <br/>P2 分級 4 小時、圍堵 24 小時 | Assumption <br/>假設 | Resolved within one business day so a P2 can be raised to P1 before the next stage of an intrusion <br/>於一個工作天內處理，以便在入侵進入下一階段前升級為 P1 |
| P3 and P4 times <br/>P3 與 P4 時限 | Assumption <br/>假設 | Verified within normal working hours <br/>於正常工作時間內查證 |
| Board updates every 2 hours during P1 <br/>P1 期間每 2 小時向董事會更新 | Assumption <br/>假設 | Aligned with the P1 containment window so the Board sees each containment decision <br/>配合 P1 圍堵時限，使董事會掌握每項圍堵決策 |
| Enhanced monitoring 7 days <br/>加強監控 7 天 | Assumption <br/>假設 | Covers at least one full weekly business cycle after recovery <br/>涵蓋復原後至少一個完整的每週業務循環 |
| Post-incident review within 10 business days <br/>10 個工作天內完成事後檢討 | Assumption <br/>假設 | Lessons are captured while evidence and recollection are fresh <br/>趁證據與記憶仍清晰時整理經驗 |

<br/>

---------

<h2 id="reference">Reference｜參考</h2>

* [APRA] [Prudential Standard CPS 234 Information Security](https://www.apra.gov.au/standards/cps-234)<br/>
* [APRA] [Prudential Standard CPS 230 Operational Risk Management](https://www.apra.gov.au/system/files/2026-05/Prudential%20Standard%20-%20CPS%20230%20Operational%20Risk%20Management%20-%20clean.pdf)<br/>
* [APRA] [Prudential Practice Guide CPG 230 Operational Risk Management](https://www.apra.gov.au/system/files/2026-05/Prudential%20Practice%20Guide%20CPG%20230%20-%20Operational%20Risk%20Management%20-%20clean.pdf)<br/>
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

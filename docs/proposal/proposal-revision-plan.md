# Capstone proposal revision plan

Apply this plan to the [Proposal tab](https://docs.google.com/document/d/1Gew1UJJ6tteb8pRplbfhstN2y-85liB6ugIGHHrobvk/edit?tab=t.p3b19guctja5). Start with prototype scope and evaluation, then address technical claims. Follow the section numbers when page numbers shift. [Revision plan 2](proposal-revision-plan-2.md)

**Professor feedback** marks an item that addresses a reviewer request. **ข้อความจากอาจารย์** quotes the original Thai comment. The team chose the six-issuer roster. The action text describes how the plan addresses each request.

Checked against a fresh export of the Proposal tab on 29 November 2026. Page numbers below refer to that export. **Resolved** marks a satisfied request. **Partly resolved** identifies what the proposal already covers and what remains. **Open** marks a pending change.

## Prototype scope and schedule

- **Must fix** · **Professor feedback** · **§§1.4 and 5, Pilot scope.** Replace the 10-company commitment with the agreed six-issuer pilot in §5 beside Table 2. Use AAPL, JPM, and WMT for the US and ADVANC, KBANK, and PTT for Thailand. Explain that these sampled issuers cover both markets, different sectors, and different filing formats. Keep §1.4 focused on the final scope of supported Thai and US listed common stocks. Remove the four-year minimum for pilot entry. Stock Detail's final target is annual and quarterly views for up to four years of available history. [Pilot data sample](../research/thai-and-us-market-data.md#pilot-earnings-timing-for-the-daily-brief) · [Filing pilot and source decisions](../requirements-questions.md#q04-supported-data-and-stock-coverage) · [Final data requirements](../final/functional-requirements.md#fr-12-financial-data-and-news)

  **Open** · §1.4 still commits to 10 companies and requires four years of statements (p. 6). §5 has no six-issuer roster (p. 18). The final Thai and US common-stock scope is already stated.

  > **ข้อความจากอาจารย์** «ยังไม่ทราบจำนวนบริษัทเริ่มต้นและข้อมูลขั้นต่ำที่ต้องมี» · «บริษัทนำร่องเลือกอย่างไร» · «โดยให้ทีมเสนอจำนวนที่ทำได้จริง»
- **Must fix** · **Professor feedback** · **§5, Minimum data and fallback.** For each pilot issuer, seek the latest filed annual statement, latest available interim filing, and matching prior-year interim filing. Check the issuer, fiscal period, reporting basis, currency, units, and source permissions. Require an approved quote source with currency and observation time, and agree on the minimum usable price history for the chart or comparison shown. If either market falls short, show only the issuers and flows that meet the applicable minimum. Label evidence gaps and disclose any market or flow omitted from the demo. Use approved structured figures only when they match the issuer, period, and reporting basis. [Open data limits](../requirements-questions.md#q04-supported-data-and-stock-coverage)

  **Partly resolved** · §1.4 already prioritizes complete datasets, permits verified structured figures, and labels gaps (p. 6). §5 still needs the pilot filing and price minimums and a concrete rule for dropping issuers or flows if a market falls short (p. 18).

  > **ข้อความจากอาจารย์** «หากข้อมูลบางตลาดไม่พร้อมจะลดขอบเขตอย่างไร» · «อาจเริ่มจากบริษัทที่มีรายงานและข้อมูลราคาครบก่อน»
- **Must fix** · **Professor feedback** · **§5, Demo acceptance.** Show Home with the market overview and Daily Brief, Stock Detail with a timestamped quote and traceable filing figure, and cited guest Q&A or comparison in both main chat and stock-bound chat. Keep the Thai interface, bilingual shared content and answers, and browser-session history in the prototype description. Place Watchlist, Portfolio, Investor Profile, and Stock Discovery in Semester 2. Keep the existing Semester 1 dates and week ranges. Use “Prototype demonstration of agreed flows” for Week 13–14 and claim completion only for verified flows. [Phase 1 scope](../phase-1-planning/functional-requirements.md#scope)

  **Partly resolved** · §5 now lists guest Home and Daily Brief, Stock Detail, Q&A and comparison in both chats, the Thai interface, bilingual answers and content, session history, and the four Semester 2 features (p. 18). It still needs observable demo checks for the quote, filing figure, and citations. Table 2 still says “First working prototype.”

  > **ข้อความจากอาจารย์** «ให้ระบุว่ารุ่นแรกต้องทำส่วนใดให้ครบ»
- **Must fix** · **Professor feedback** · **§4.1 and §6, Semester 2 timing and ownership.** Verify the start date and week ranges in the schedule, and verify owners for Watchlist (Sivikom), Portfolio (Chonlanan), Investor Profile (Thananan), and Stock Discovery (Napat). The reviewed export had the timing and named owners. Reference §4.1 from the corresponding schedule row if the assignments are listed there.

  **Resolved** · §4.1 names all four owners (p. 17). §6 gives the 4 January 2027 start date and Table 3 gives week ranges (pp. 18–19). Those satisfy the professor’s request. The Week 7–10 row could still link to §4.1.

  > **ข้อความจากอาจารย์** «ตารางแผนภาคการศึกษาที่ 2 ควรเพิ่มช่วงเวลา และตรวจผู้รับผิดชอบ Watchlist, Portfolio, Investor Profile และ Discovery ให้ครบด้วย»

## Evaluation

- **Must fix** · **Professor feedback** · **§1.3 (O5) and §6, Comparison.** Name the answer-model and retrieval comparisons. Use the same questions, reference evidence, and scoring rules across systems in each comparison, including prior LLMFA if retained. Disclose any material setup differences. Remove the generic “baseline system” and RAGAS promises unless the team defines their roles. [Evaluation design](../rfcs/financial-evidence-retrieval.md#evaluation-datasets-and-runs)

  **Partly resolved** · §6 uses common questions and reference evidence, names the three retrieval methods, and holds evidence constant across answer models (p. 19). The answer-model candidates are unnamed in §6. O5 still promises a generic baseline and RAGAS without defining either role (p. 6).

  > **ข้อความจากอาจารย์** «หากเปรียบเทียบกับระบบเดิม ควรใช้คำถามและข้อมูลอ้างอิงชุดเดียวกัน»
- **Must fix** · **Professor feedback** · **§6, Table 4.** Give each row a test case, reference answer or comparison where relevant, reviewer or measurement method, and pass rule. Add a fixed-period ADVANC filing question whose answer must match the company, period, and stated unit. Use a hand-checked current-FX Portfolio calculation. Ask a question the approved evidence cannot answer and check that the system states the gap. Use paired Thai and English questions about the same filing and check that facts, sources, and cutoff agree. [Valuation acceptance example](../final/functional-requirements.md#fr-22-current-fx-valuation)

  **Partly resolved** · Table 4 covers filing accuracy and citations, hand-checked calculations, missing data, and Thai–English consistency, with pass criteria and an ambiguous SCB example (pp. 19–20). It still needs worked prompts and reference answers for the four requested cases, plus who checks or measures each row.

  > **ข้อความจากอาจารย์** «ยังไม่เห็นชุดคำถาม วิธีเปรียบเทียบ และเกณฑ์ที่ทีมจะใช้ตัดสินผล» · «แต่ละด้านจะทดสอบด้วยอะไร ใครตรวจ และเทียบกับระบบใด»
- **Must fix** · **Professor feedback** · **§6, Scoring and user benefit.** Name Worralop as evaluation owner and assign an observer for beginner sessions. Have a beginner use Stock Detail and AI Chat to find the correct filing figure, identify its period, and verify its source. Compare with an equivalent task using the original filing. Record time, correctness, and unaided completion. Define response latency from question submission to a usable cited answer under the same workload. State which overall pass thresholds still need team agreement and settle them before the held-out evaluation. This round needs the protocol. [Open evaluation targets](../requirements-questions.md#q08-release-quality-and-evaluation)

  **Partly resolved** · §4 names Worralop as evaluation owner (p. 17). Table 4 already includes beginner Portfolio and Investor Profile tasks and median and 95th-percentile response times (p. 20). It still needs the observer, timed filing-verification task and original-filing comparison, response-time endpoints, and agreed overall thresholds.

  > **ข้อความจากอาจารย์** «ต้นแบบจะทำได้ครบแค่ไหน และจะตรวจอย่างไรว่าระบบช่วยผู้ใช้ได้จริง» · «รอบนี้ยังไม่จำเป็นต้องมีผลทดลองครบ แต่ควรเห็นแผนที่นำไปทำต่อได้»

## Technical claims and cuts

- **Must fix** · **Professor feedback** · **§§2.1, 2.4, and 3.1, Dynamic RAG.** Define scheduled ingestion and indexing as evidence maintenance. Explain what adapts at question time, including filtering by issuer, period, and cutoff, and bounded additional retrieval when evidence is insufficient. Distinguish this from the paper's query-dependent document ordering and count. Cut the blanket claim that conventional RAG uses static data, including in §1.5. Trim the generic RAG discussion to stale evidence, scope mismatches, and unsupported claims. [DynamicRAG paper](https://arxiv.org/abs/2505.07233)

  **Partly resolved** · §2.1 distinguishes the cited paper’s reranking and describes scheduled refresh, request-time filters, and bounded retries. §3.1 describes those operations separately (pp. 8 and 11). §2.1 still defines the project’s use of “dynamic” around keeping evidence current, and §1.5 still says “conventional static RAG” (p. 7).

  > **ข้อความจากอาจารย์** «ควรนิยามให้ชัดว่า “dynamic” ของโครงงานหมายถึงส่วนใด» · «ควรแยกจากการอัปเดตฐานข้อมูลตามเวลา และปรับข้อความที่เหมารวมว่า RAG ทั่วไปมีฐานข้อมูลคงที่»
- **Must fix** · **Professor feedback** · **§§1.1 and 2.1–2.4, Claims about other systems.** Attribute LLMFA results to its own evaluation. Keep the documented GDP example that omitted the requested subtraction and the broken citations. Support claims about freshness, calculation errors, market coverage, or private data using specific test cases or documentation. Narrow untested claims to an evaluation question or a project requirement.

  **Partly resolved** · §2.2 already cites documented capabilities, states which Perplexity capabilities the team has not tested, and cites LLMFA’s missed GDP subtraction and broken links (pp. 8–9). §1.1 still makes broad claims about other platforms’ cross-market coverage and personalization without evidence (p. 5).

  > **ข้อความจากอาจารย์** «รองรับคำกล่าวถึงข้อจำกัดของระบบอื่นด้วยหลักฐาน» · «หากเป็นข้อสังเกตจากการทดลองของทีม ให้บอกกรณีที่ทดลอง หากยังไม่ได้ตรวจ ควรลดระดับคำกล่าวให้เหมาะสม»
- **Must fix** · **§§1.4–1.5, Scope and benefits.** Remove the “Phased Feature Rollout (MVP vs. Full Scope)” framing and keep prototype delivery details in §§4–6. Drop the `yfinance` reference from scope. Cut the implied regulatory compliance claim unless sourced. Replace promises of cost and latency savings with measurable evaluation outcomes.

  **Open** · The MVP/full-scope framing, the library reference, the implied SEC compliance claim, and the cost and latency savings claim all remain (pp. 6–7).
- **Must fix** · **§§2.4, 3, 4.2, 5, and 7, Implementation claims.** Remove phrases such as “evolving the prior capstone architecture,” “the project keeps,” and “replaces the FastAPI backend.” Remove references to querying through the current application’s adapter and wording that implies existing pages, code, or contracts are carried into the final system. In §5, remove the claim that the main pages were implemented but do not yet operate reliably. Keep prior LLMFA as attributed related work. [Prior design review](../research/llmfa-diagram-review.md)

  **Partly resolved** · §3.1 now calls this the proposed final system and describes requesting market observations without referring to the existing adapter (p. 11). §2.4 still uses the architecture-inheritance wording, §4.2 assumes first-sprint contracts, §5 says the implemented pages do not yet operate reliably, and §7.3 still refers to the server-side adapter (pp. 10, 17–18, 21).
- **Must fix** · **§§7.1–7.3 and final edit.** Replace “this work builds on” and “a new implementation” with precise prior-work attribution. Cut unsupported claims about provider rights, non-public distribution, or legal compliance. Scan headings, tables, captions, and diagram labels for leftover prototype, MVP, or code-reuse claims. Label any preliminary exhibits the team retains. [Data source research](../research/thai-and-us-market-data.md#sources-by-data-type)

  **Open** · §7 retains “this work builds on,” “a new implementation,” and the distribution, provider-terms, and PDPA claims. The section gives no supporting citation for those claims (p. 21).

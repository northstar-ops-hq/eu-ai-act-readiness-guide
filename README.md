# EU AI Act After the Digital Omnibus: Quick Reference

A short, source-linked reference to the EU AI Act â€” Regulation (EU) 2024/1689 as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI) â€” covering the application timeline, Annex III high-risk classification, Annex IV technical documentation for providers, and Article 50 transparency duties.

## Applicable Regulation & Official Sources

- **Applicable Regulation:** `Regulation (EU) 2024/1689 (EU AI Act) as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI, entered into force 27 July 2026), together with Commission Guidelines on Article 50 Transparency (OJ C/2026/6005, 12 November 2026)`
- **Official Sources:**
  - EUR-Lex Reg. (EU) 2026/1744: https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng
  - EUR-Lex Reg. (EU) 2024/1689: https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng
  - Commission Art. 50 Guidelines (OJ C/2026/6005): https://eur-lex.europa.eu/eli/C/2026/6005/oj/eng
  - EC AI Omnibus Notice: https://digital-strategy.ec.europa.eu/en/news/ai-omnibus-enters-force
  - EC Art. 50 FAQs: https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act
  - EU AI Act Service Desk: https://ai-act-service-desk.ec.europa.eu/

## Verified Post-Omnibus Timeline Summary
- **2 Feb 2025 (In Force):** Art. 4 AI Literacy support & original Art. 5(1)(a)-(h) Prohibited Practices.
- **2 Aug 2025 (In Force):** GPAI Models (Art. 51â€“55; legacy GPAI due 2 Aug 2027 per Art. 111(3)) & Art. 99 Penalties (excl. Art. 101). Fine-cap split: For **SMEs** (including start-ups qualifying as SMEs), **Article 99(6)** applies the lower of the fixed amount and turnover percentage in paragraphs **3, 4, and 5** (including Art. 5). For **SMCs**, **Article 99(6a)** applies that lower-cap rule **only to paragraphs 4 and 5**. Article 99(5) applies to supplying incorrect, incomplete, or misleading information in reply to a request by notified bodies or national competent authorities.
- **2 Aug 2026 (In Force):** Art. 50 Transparency Obligations (Art. 111(4) grace period for pre-Aug 2, 2026 synthetic content systems ended 2 Dec 2026; Commission Guidelines OJ C/2026/6005 published 12 Nov 2026).
- **2 Dec 2026 (In Force):** Expanded Art. 5(1)(ba)-(bb) & (1a)-(1b) NCII/CSAM bans (Reg. (EU) 2026/1744).
- **2 Dec 2027:** Annex III standalone High-Risk AI (Art. 6(2)); note that Annex III point 2 (critical infrastructure) uses national-level registration (`Art. 49(3)/(5)`) and is excluded from Art. 27 FRIA and Art. 86 explanation duties.
- **2 Aug 2028:** Annex I product-safety embedded High-Risk AI (Art. 6(1), where mandatory third-party conformity assessment applies).

# Annex III High-Risk Classification

Under Regulation (EU) 2024/1689 as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI, entered into force 27 July 2026), the primary compliance deadline for **Annex III standalone High-Risk AI systems (Art. 6(2))** is **2 December 2027** (while **Annex I product-safety embedded High-Risk AI systems under Art. 6(1)** apply from **2 August 2028**, where the AI system is a safety component or covered product subject to mandatory third-party conformity assessment).

## Key Classification Rules
1. **Complete Art. 5 Screening First (In Force):** Original Art. 5(1)(a)-(h) bans have been in force since 2 Feb 2025, and expanded Art. 5(1)(ba)-(bb) NCII/CSAM bans entered into application on 2 Dec 2026. Do not rely on any preliminary low-risk classification until Art. 5 screening is explicitly ruled out. Fine-cap distinction: for **SMEs** (including start-ups qualifying as SMEs), **Article 99(6)** applies the lower of the fixed amount and turnover percentage in paragraphs **3, 4, and 5**; for **SMCs**, **Article 99(6a)** applies that lower-cap rule **only to paragraphs 4 and 5**.
2. **Annex III Domain Nuances (Point 2 & Point 5(b)):**
   - **Annex III Point 2 (Critical Infrastructure):** Subject to **national-level registration (`Art. 49(3)/(5)`)** rather than the public EU database path, and **excluded from Art. 27 FRIA and Art. 86 explanation rights**.
   - **Annex III Point 5(b) (Creditworthiness):** Applies to creditworthiness assessment of **natural persons** (excluding fraud detection); pure legal-entity corporate financial-statement scoring falls outside point 5(b) unless natural-person data or profiling is involved.
3. **Art. 6(3) Derogation & Profiling Override:** An Annex III system is not considered high-risk under **Art. 6(3)** ONLY if it **does not pose a significant risk of harm to the health, safety, or fundamental rights of natural persons â€” including by not materially influencing the outcome of decision making** â€” AND satisfies one of the specific statutory conditions in **Art. 6(3)(a)â€“(d)** (narrow procedural task; improving the result of a previously completed human activity; detecting decision-making patterns or deviations without replacing or influencing previously completed human assessment without proper human review; or performing a preparatory task for an Annex III assessment), AND performs **no profiling of natural persons**. Within Annex III domains, profiling of natural persons always overrides Art. 6(3). Providers claiming Art. 6(3) must document their assessment in writing before market placement (Art. 6(4)) and register under **Art. 49(2)** using the streamlined Annex VIII fields (Reg. 2026/1744 Recital 22).
4. **Provider, Deployer, Authorised Representative & Value-Chain Roles:** Providers bear Art. 9â€“17, Annex IV, and Art. 43â€“49 conformity duties; Deployers bear Art. 26(1)-(11), Art. 27 FRIA (where applicable), and Art. 86 explanation duties (where applicable). Under **Art. 25(1)**, placing your name or trademark on an existing high-risk AI system (without prejudice to contractual arrangements stipulating otherwise under **Art. 25(1)(a)**), making a substantial modification so that it remains high-risk (**Art. 25(1)(b)**), or modifying the intended purpose of a non-high-risk system so that it becomes high-risk (**Art. 25(1)(c)**) makes you a **Provider**. Separately verify any written mandate as an **authorised representative** (`Art. 3(5)` / `Art. 22`). For a valid Art. 6(3) assessment, Importers and Distributors should request the providerâ€™s assessment and applicable registration evidence as a **due-diligence measure**.

# Annex IV Technical Documentation (Providers)

Compiling **Annex IV Technical Documentation (`Art. 11(1)`, `Art. 16(a)` & `Art. 16(d)`)** is strictly a **Provider** obligation (or a party deemed a Provider under **Art. 25**). Under Regulation (EU) 2026/1744:
- **Annex III standalone High-Risk AI deadline:** **2 December 2027**
- **Annex I product-safety embedded High-Risk AI deadline:** **2 August 2028** (where mandatory third-party conformity assessment applies under Art. 6(1))

## Statutory 9-Point Annex IV Mapping & Post-Omnibus Updates for Providers
1. **Align to All 9 Statutory Annex IV Points:** Operational documentation outlines must trace cleanly to all 9 points of Annex IV â€” explicitly covering **Point 4** (appropriateness of performance metrics), **Point 6** (description of relevant changes made by the provider to the system through its lifecycle), **Point 8** (copy of the EU Declaration of Conformity under Art. 47), and **Point 9** (detailed description of the post-market monitoring system and plan under Art. 72) â€” recording concrete evidence or documented N/A rationale for every point.
2. **SME & Small Mid-Cap (SMC) Simplified Form (`Art. 11(1)`):** Reg. (EU) 2026/1744 extends simplified Annex IV technical documentation access to both SMEs and SMCs.
3. **Art. 4a Bias-Detection Safeguards (`Art. 4a(1)-(2)`):** Processing special-category personal data for bias detection/correction requires strict necessity, security, access control, and deletion safeguards under Art. 4a â€” covering both qualifying Providers and qualifying Deployers (`Art. 4a(2)`).
4. **Standards Accuracy (`Art. 40`):** Voluntary international standards such as **ISO/IEC 42001** and **ISO/IEC 23894** are useful internal management frameworks (tracked in Statuvance as voluntary best-practice control `CTL-10`), but as of `2026-12-23` they are **NOT** OJEU-published CEN/CENELEC EU AI Act harmonised standards and do not confer automatic presumption of conformity under Article 40.

# Article 50 Transparency

Unlike High-Risk AI deadlines, **Article 50 Transparency obligations were NOT delayed by Regulation (EU) 2026/1744** â€” they entered into application on **2 August 2026**. In addition, the **Article 111(4)** 4-month grace period for pre-2 August 2026 synthetic content systems under Art. 50(2) **expired on 2 December 2026**, and the European Commission published its **Article 50 Guidelines (OJ C/2026/6005)** on **12 November 2026**.

## Role-Split Operational Checklist (Multiple Triggers Can Apply Simultaneously)
- **Art. 50(1) Direct Interaction (Provider duty; Deployer verifies UI):** Disclose AI interaction at first contact (Art. 50(5)) to ALL natural persons â€” **including internal employees** â€” unless obvious from circumstances to a reasonably well-informed person or law-enforcement exempt.
- **Art. 50(2) Synthetic Content Marking (Provider duty):** Embed machine-readable provenance/detectability marks on synthetic audio, image, video, and text outputs (exempt for standard editing assistance or non-substantial alteration of input semantics).
- **Art. 50(3) Emotion Recognition / Biometric Categorization (Deployer duty):** Inform exposed natural persons in advance where lawful outside Art. 5 bans and comply with GDPR.
- **Art. 50(4)â€“(5) Deepfakes, Public-Interest Text & Artistic/Satirical Works (Deployer duty):** Clearly disclose deepfakes; disclose AI-generated or manipulated text published to inform the public on matters of public interest, **except where the AI-generated content has undergone a process of human review or editorial control AND a natural or legal person holds editorial responsibility for the publication of the content** (Art. 50(4)). Where deepfake or synthetic content forms part of an evidently artistic, creative, satirical, fictional, or analogous work, **Art. 50(4)** does NOT grant a blanket total exemption â€” instead it permits an **adapted disclosure** in an appropriate manner that does not hamper the display or enjoyment of the work. Confirm all other narrow statutory exceptions case by case against Art. 50 and Commission Guidelines OJ C/2026/6005.

## Free Preliminary Triage

For a first orientation, Statuvance offers a free, browser-only preliminary triage aligned to Regulation (EU) 2026/1744, with multi-select Art. 50 triggers: https://statuvance.pages.dev

The triage has no email gate; triage logic runs locally in your browser with no Statuvance analytics scripts. It is a self-report triage only, not an automated legal review.

---

Informational templates only. Not legal advice or certification.

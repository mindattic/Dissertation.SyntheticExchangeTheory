# Research notes: locators for Chapters 1 to 3 (front matter to formal statement)

Locators added on 11 December 2026 in the full read of the front matter and Chapters 1 to 3 (Appendix D.19.1). Each entry records what was opened today, which version, and where the cited passage is. The copies were read through a web fetch that returns the page's text to the reader in summarized form; the locators below are where the passage was found, and the quoted wording should be checked against the source before any is quoted in the text. No PDF with printed page numbers was opened, so the locators are sections, figures, tables, equations or named headings, which are stable across preprint and published versions; where the version read differs from the version cited this is said. No verification level in D.1 to D.3 is changed by these notes.

## Model collapse, data supply and substitution (Chapters 1 to 3)

### Shumailov2024
- Shumailov et al. (2024), *Nature, 631*, 755–759.
- Opened: PMC full text of the published article (PMC11269175).
- Locators: tails lost first, then reduced variance: "Main" and "What is model collapse?" (Definition 2.1, early and late collapse); OPT-125m fine-tuned over generations: "Model collapse in language models", Figure 1; ten epochs with 10% of the original data preserved gives "only minor degradation": same section (Figure 1c by the main text).

### Alemohammad2024
- Opened: arXiv HTML 2307.01850 (v1), to Appendix G. Fully synthetic loops lose quality or diversity: Sections 1.2 and 3 (3.3, 3.4; Figures 4 to 7). Enough fresh real data keeps quality and diversity: Section 5 (Figures 11, 12).

### Jangjoo2026
- Opened: arXiv HTML 2506.20623v2 (preprint dated 2025; the published PRL version, cited as 2026, carries a different title and an added author). Maximum-likelihood retraining converges to absorbing states that amplify initial biases: abstract; section "Closed-loop learning under ML", Equations 5 and 6, Figure 1; Equation 9 (probability of take-over equals initial frequency); Discussion.

### GuoY2024
- Opened: arXiv HTML 2311.09807 (v2) in full, and the ACL Anthology landing page (pp. 3589–3604 confirmed; PDF not opened). Lexical decline: Section 4.2, Table 2; syntactic decline, steepest in creative tasks: Section 4.2; semantic diversity most stable: Section 4.2. Counter-evidence: for scientific abstracts syntactic diversity rises at the third iteration (Table 2).

### Dohmatob2025
- Opened: arXiv HTML 2410.04840 (v2), about the first half. Collapse persists in mixing while the synthetic fraction does not vanish: Section 1.1 (Result 1), Section 3.1 (Corollary 1), Section 3.3; iterative mixing: Section 5.2. The statement that mixing helps only if real data grows at least as fast as synthetic data was **not** found in the part read; the citation is left without a locator (D.19.1).

### Hoffmann2022
- Opened: arXiv HTML 2203.15556 (v1). Over 400 models; size and tokens scaled equally: abstract, Sections 1 and 3.

### Muennighoff2023
- Opened: arXiv HTML 2305.16264 (v5), about half. Up to four epochs negligible; value of compute decays toward zero: abstract, Section 1, Section 6, Figures 4 and 5. Section 6 also reports gains continuing to about 16 epochs before diminishing sharply.

### Villalobos2024
- Opened: arXiv HTML 2211.04325 (v2). Exhaustion between 2026 and 2032: abstract and Section 5; median 2028: Section 2.5. PMLR pages not opened.

### Bestvater2026
- Opened: Pew Research Center Data Labs page of 20 August 2026 (web page, no page numbers). 10% of sampled pages show significant signs of machine authorship and over a third of pages published since the chatbot's release: introduction; detectors misclassify individual documents: section "What are some common features of AI-authored text?". The sample size and month were seen only in search snippets, not in the fetched text.

### Ouyang2022
- Opened: ar5iv 2203.02155, first half. 1.3B outputs preferred over 175B: abstract, Section 1, Figure 1.

### Christiano2017
- Opened: arXiv abstract page only. No section locator; the claim is the paper's central result and is left as a citation of the work's argument.

### Gerstgrasser2024
- Opened: arXiv HTML 2404.01413 (v2). Linear model, bounded error under accumulation: Section 3 (Theorems 1 and 2); experiments: Section 2 (transformers 2.1, diffusion 2.2, VAEs 2.3). For VAEs accumulation slows but does not stop the rise in error.

### Kazdan2024
- Opened: arXiv HTML 2410.16713 (v4). Gradual degradation under a fixed budget: abstract, Section 3, Section 5.

### Schaeffer2025
- Opened: arXiv HTML 2503.03150 (v2). Eight definitions: Section 2; scenarios readily avoidable: Section 4.1; Section 5 says tail loss will occur at an unclear rate.

### Silver2018
- The Science author manuscript could not be opened (HTTP 403); only the 2017 arXiv preprint, a different text, was opened. No locator added.

### GuoD2025
- Opened: arXiv HTML 2501.12948 (v2), to Appendix B.3.3. R1-Zero trained by reinforcement learning without supervised fine-tuning: Sections 1, 2, 2.3; cold-start curated data: Section 3; scaling pure reinforcement learning to hard-to-evaluate tasks an open challenge, with human annotation used where no reliable signal exists: Section 6. The paper does not use the phrase "domains without automatic verification"; Section 2.9 now paraphrases Section 6.

### Feng2024
- Opened: arXiv HTML 2406.07515 (v2). Verifiers, even imperfect, prevent collapse: abstract, Section 4.3 (Theorem 4.2), Section 6.

### Lee2024
- Opened: arXiv HTML 2309.00267 (v3). Parity with RLHF on three tasks: Section 4.1; labeler an off-the-shelf model: Sections 2.1 and 3.2. Counter-evidence: AI-feedback reward models are less accurate (Appendix G).

### Hafner2025
- Opened: arXiv HTML 2301.04104 (v2, preprint). Over 150 tasks; diamonds from scratch without human data: abstract, "Minecraft" section, Figure 5.

### HaSchmidhuber2018
- Opened: arXiv abstract and the interactive article. No numbered locator; cited for the work's argument.

### Firoozi2025, OpenX2024, Khazatsky2024, Zhao2020
- Firoozi: arXiv HTML 2312.07843, data scarcity: Section VI-A. Open X-Embodiment: arXiv HTML 2310.08864 (v9), datasets narrow and robot-specific: Sections I and II ("fragmentation" is the dissertation's paraphrase). DROID: arXiv HTML 2403.12945 (v2), collection by 50 human data collectors by teleoperation: Section III. Zhao et al.: arXiv HTML 2009.13303 (v2), persistent sim-to-real mismatch: Sections V and VI.

### Longpre2024
- Opened: arXiv HTML 2407.14933 (v2). About 14,000 domains: abstract, Section 6; more than a quarter of critical C4 sources fully restricted: abstract (28%+), Section 1 and Section 3.1; terms of service: "nearly 45%" carry some restriction (Section 4), which is broader than a restriction on crawling, so Section 2.7 was restated; inconsistent signals and protocols not designed for the purpose: Section 3.2, Figure 3.

### Shumailov2024 (pages)
- Also opened: the Nature article PDF as text. Tails lost; collapse in GMMs, VAEs and LLMs; Definition 2.1: p. 755. "Model collapse is universal across various families": p. 757. Page boundaries were inferred from markers in the extracted text and could be off by one.

## Chapter 1 sources

### PerzanowskiSchultz2016
- Opened: Internet Archive full-text copy of the MIT Press 2016 open-access edition (archive.org, endofownership00perz), the first ~15% read. Amazon's remote deletion of purchased Kindle copies of *1984*: Introduction, pp. 1–2; "you don't own the books you bought; you merely license them": p. 2; Kindle terms "licensed, not sold": p. 4. The edition was inferred from the file, not from its copyright page.

### Bengio2025
- Opened: arXiv PDF 2501.17805v1 (the report's printed pagination), in windows. Experts disagree about the likelihood of loss of control in the next several years: Section 2.2.3 "Loss of control", p. 102 (also the Key Information box, p. 100, and the Executive Summary).

### Kapoor2024_OpenFMs
- Opened: PMLR published PDF (kapoor24a). "We define open foundation models as foundation models with widely available model weights": Section 2, with the same sentence in footnote 1 of Section 1.

### Villalobos2024 (pages)
- Also opened: PMLR published PDF (villalobos24a); the 2026–2032 statement is in Section 5 (p. 9 of the PDF's own pagination, which does not show the proceedings range), so the section is cited.

### Longpre2024 (published version)
- Also opened: the NeurIPS 2024 proceedings PDF, first ~60%. Abstract: 28%+ of the most actively maintained critical C4 sources fully restricted; Section 1, Key Finding 1: about 25%+ of tokens from the most critical domains in one year; Section 3.1: 20–33%. The PDF carries no proceedings page numbers.

### Popper1959_Logic
- Opened: Internet Archive copy of the Routledge Classics edition (2002, e-Library 2005 printing), first ~10%. Falsifiability as a criterion of demarcation: Section 6 (about pp. 17–20; the exact page was not fixed, so the section is cited).

### Hume1741
- Opened: Liberty Fund text of the Miller edition on econlib.org (Part I, Essay VI, first paragraph: "every man ought to be supposed a knave"), without Miller's page numbers. The locator pp. 42–43 is the one already given in Section 3.2 from the reading recorded in D.3 and D.5; today's copy confirms the passage, not the page.

### Madison1788
- Opened: Avalon Project text of Federalist No. 51. In Avalon's paragraphing, "Ambition must be made to counteract ambition" and "If men were angels" are both in paragraph 3 (checked by two separate fetches).

### Soares2015
- Opened: MIRI-hosted PDF of the AAAI 2015 workshop paper, without page numbers. Incentive to resist correction: Section 1, paragraph 2; definition of corrigibility: Section 1.1; incentive to prevent shutdown: Section 1.2.

## Chapter 2 and 3 sources: exchange, consent, data governance, law

### Homans1958
- Opened: author-course copy of the published article (AJS 63(6), page markers shown), read whole. Profit = reward minus cost: p. 603 (also p. 606); distributive justice as a condition of group equilibrium, with the parties' profits tending to equality: p. 604. The phrase "proportional to investments" was **not** found in the article; Section 2.1 was restated to what p. 604 says (Correction below).

### Emerson1962 (balancing operations)
- Opened: course copy of the published article (ASR 27(1), page markers). "Balancing operations", four generic types: p. 35; withdrawal and network extension: p. 36; coalition formation: p. 37; emergence of status: p. 39.

### Acquisti2015
- Opened: author-hosted copy of the published Science article. The three themes (uncertainty, context-dependence, malleability) are listed together on p. 509.

### Solove2024
- Opened: the published BU Law Review PDF, front matter and contents. Weak, restricted license and the duties: pp. 594, 598; duty of loyalty: Part III.B.2.c, p. 634; duty to avoid unreasonable risk: Part III.B.2.d, p. 635 (start pages from the table of contents).

### Susser2019
- Opened: published HTML (no pages). Definition and contrast with persuasion and coercion: Section 1; harm to the decision process, not its outcome: Section 2.

### Mathur2019
- Opened: ar5iv of the arXiv version (the version read in D.1). ~11K sites, 1,818 instances, 22 third parties: abstract, Section 1, Section 5, Section 5.2.2. ACM page heads seen in an extracted PDF were not relied on.

### BarocasNissenbaum2014
- Opened: author-hosted copy with the chapter's pagination. Transparency paradox: pp. 58–59; tyranny of the minority: pp. 61–63; holds even if individuals decide well for themselves: p. 61.

### Viljoen2021
- Opened: published Yale Law Journal PDF, front matter and contents. Vertical and horizontal relations: Part II.B–C, pp. 607–609; propertarian (including data as labor) and dignitarian reforms: Part III, pp. 617–628; data as a democratic medium: Part IV, p. 634.

### ArrietaIbarra2018
- Opened: AEA abstract page and the publisher's research page only. Countervailing power (competition, a data labor movement, regulation) is in the abstract; no body locator.

### LanierWeyl2018
- Opened: author-hosted reprint. "Mediators of individual data": section "MIDs".

### Zwolinski2022
- Opened: SEP Winter 2022 archive, read through Section 3. Mutually advantageous exploitation: Sections 2.1.2–2.1.3; competitive-market (fair market value) benchmark: Section 2.2.2.1; background injustice not necessary: Section 2.2.2.2; moral weight and moral force, and addressing the vulnerability directly: Section 3.

### HardjonoPentland2019
- Opened: ar5iv, whole paper. Credit-union analogy: Section 3 (also Section 1).

### AdaLovelace2021
- Opened: web version, through Chapter 3. No one-size-fits-all mechanism and purpose as the starting point: executive summary; Chapter 3, "Establish a clearly defined purpose".

### Vincent2021, Vincent2019
- Data leverage: ar5iv of arXiv 2012.09995, not read to the end. Data strikes, poisoning, conscious data contribution: Sections 3.1–3.3; diminishing returns limit small strikes: Sections 3.1.3 and 4.3.
- Data strikes: NSF public-access copy of the published paper (pp. 1931–1943). Strikes can significantly harm recommender performance: p. 1932; a 30% strike costs users roughly half the benefit of personalization: p. 1937, Figure 3; the same strike reduces raw hits by only 0.7%: p. 1936, Figure 2. The last result was added to Section 2.7 as counter-evidence.

### FarrellKlemperer2007
- Opened: a 2006 preliminary draft (eScholarship), not the 2001 draft recorded in D.1 nor the published chapter; section numbers may differ, so no locator was added. Bargain-then-ripoff: Section 2.9 of that draft; incompatibility sought too often: abstract.

### EU law
- Opened: EUR-Lex texts. Data Act (Regulation 2023/2854), art. 29(1): no switching charges from 12 January 2027. AI Act (Regulation 2024/1689), art. 113: Chapters I–II from 2 February 2025; Chapter V (general-purpose models) from 2 August 2025.

### Card2024
- Opened: NIH author manuscript (PMC11328962, XML). Over 248 cumulative hours over 8.4 months: abstract and Results ("Conversational speech using the brain-computer interface"); the voice resembled his own: Discussion. No journal page breaks in this copy.

### Not located today
- Blau (1964), Cook et al. (1983), Solove (2013), Manson & O'Neill (2007; Cambridge Core shows Chapter 4 at pp. 68–96, passage not seen), Radin (1987), Hirschman (1970; the "revenues drop, membership declines" passage was found by full-text search of the scan, page not shown), Delacroix & Lawrence (2019), Solum (1992), Binmore et al. (1986), Binmore et al. (1989; abstract only), Fishback (1992), Abramitzky (2008; working-paper abstract only), Jones & Marinescu (2022; abstract only). Fishback: the 1986 *Journal of Economic History* article was found but the 1992 work cited was not opened.

## Corrections to the draft

- Section 2.7: "terms of service restricted crawling for close to half of it" restated as some form of restriction in the terms of service of domains making up close to half of it (Longpre et al., Section 4).
- Section 2.9: D. Guo et al. (2025) now reported in its own terms (an open challenge for tasks without a reliable reward signal).
- Section 2.1: the second Homans (1958) citation said fairness judgments track whether rewards are proportional to investments; the article does not say so. It now reports distributive justice as p. 604 states it.
- Section 2.7: the Vincent et al. (2019) result that a 30% strike barely reduces raw hits was added beside the finding that strikes degrade performance.

## Synthesis notes

The model-collapse evidence carries section and figure locators throughout; page locators await a reading of the published PDFs.

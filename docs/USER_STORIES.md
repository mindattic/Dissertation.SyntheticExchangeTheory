---
codex: 1
project: Dissertation.SyntheticExchangeTheory
code: SET
layer: stories
status: living
updated: 2026-10-13
---
<!-- GENERATED from MindAttic.Tickets/data/Tickets.db by `tickets db render`. Do not edit: this file is rewritten from the database; change stories and tickets with the tickets CLI. -->

# Dissertation.SyntheticExchangeTheory — User Stories
> ✅ done (shipped & tested) · 🟡 partial · ⬜ planned. Every ✅ cites the test.

## Priority backlog
- SET-T2 is the blocking decision: whether Ch. 7's agrarian settlement stays the pilot's
  primary empirical test, is reframed as the final stage of a staged validation program, or
  is replaced. Ryan to decide before any further Ch. 7 / Appendix B editing.

## Tickets
> Permanent log of every change and fix — this repo's ticket system. Rows are append-only: never
> delete or reword one; only move its Status (open → closed / wont-do) and fill in Ref. Status is
> a word, not a glyph, so tickets don't count toward the story index. Keep this section last.

| ID | Date | Type | Status | Summary | Ref |
|---|---|---|---|---|---|
| SET-T1 | 2026-10-12 | docs | closed | Start the permanent ticket log in USER_STORIES.md | — |
| SET-T2 | 2026-10-13 | docs | closed | Ryan flagged that the closed agrarian settlement (Ch. 7) may not be a scientifically adequate test of the exchange mechanism: it's slow, expensive, hard to iterate, and confounds farming/physical-survival risk (land yield, livestock, Biosphere-2-style failure modes) with the actual hypothesis (designed dependence shifts behavior toward wellbeing). Discussed cheaper/faster precursor designs: agent-based simulation of the Ch. 3 formal model (Appendix A), a lab-style exchange experiment (human participants + AI principal, randomized dependence), and a digital-native pilot (small online cooperative/platform economy with a compute currency, no physical self-sufficiency requirement). Decision needed: keep agrarian as primary test, reframe it as the last stage of a staged program, or replace it. | Decision made 2026-10-17: replace the Ch. 7 agrarian/farm pilot outright (not keep, not reframe as staged final step); superseded by SET-T12/SET-T13 |
| SET-T3 | 2026-10-13 | docs | closed | Blocked on SET-T2. Draft the staged-validation framing chosen in SET-T2 (new section or chapter): simulation stage, lab-experiment stage, digital-native pilot stage, and how each feeds into or precedes the physical settlement. | Superseded by SET-T13: the staged-validation framing assumed the physical settlement stays in as a later stage; Ryan rejected the agrarian/farm design specifically, not the idea of an eventual real-world test, so SET-T13 restarts the design search |
| SET-T4 | 2026-10-13 | docs | closed | Blocked on SET-T3. Revise Ch. 7 §7.11 and Appendix B (design summary, hypotheses, replication plan) to reflect the chosen validation strategy and its staging. | Superseded by SET-T12/SET-T13: Ch. 7 and Appendix B are being removed outright (SET-T12), not revised to match a staged strategy |
| SET-T5 | 2026-10-15 | chore | closed | Remove duplicate command copies (/quickload, /quicksave) now centralized at the user level (~/.claude/commands) | M.FLOW-T14 |
| SET-T6 | 2026-10-16 | chore | closed | install.ps1 adds this repo's 15 .prose/commands stubs for the shared global commands, so any LLM client finds them | mindattic-agent-standard/install.ps1 run 2026-10-16 |
| SET-T7 | 2026-10-16 | chore | closed | Bug hunt: run an exhaustive /bughunt over the whole repo and fix every real bug found (each fix under its own fix ticket), then hunt again; close this only when a full pass finds nothing | 6e1c618e2abb26ca2b0e7f8e58a30593d3e7a46a |
| SET-T8 | 2026-10-16 | chore | wont-do | Run the full unit test suite and fix every failure (each under its own fix ticket) until it passes; put the passing run in --ref. No test project: close this wont-do saying so | portfolio reset: open-ended suite sweep; no test project |
| SET-T9 | 2026-10-16 | chore | wont-do | Clean up code and docs: remove dead code, stale comments and outdated or duplicated docs, and simplify where behaviour doesn't change (/simplify); tests stay green | portfolio reset: open-ended clean-up sweep, out of scope |
| SET-T10 | 2026-10-16 | docs | closed | Bring README.md up to date with the code as it is now (what it is, setup, usage, commands, current state), following codex-standard/README-STYLE.md; README.htm regenerated if the repo has one | already done: README updated for the joined Chapter 8 and Appendix C (0a39f4e, 26 Nov) |
| SET-T11 | 2026-10-16 | docs | closed | Update USER_STORIES.md | — |
| SET-T12 | 2026-10-17 | docs | closed | Remove Chapter 7 (The Prototype: A Closed Agrarian Pilot) and Appendix B (its pre-registration protocol) entirely, and scrub every cross-reference to the agrarian/farm pilot across Ch. 1, 3-6, 8, 10, Appendix C glossary, README.md and docs/USER_STORIES.md; renumber remaining chapters/appendices and update export.json to match | Superseded by SET-T14/SET-T15: Ryan corrected the sequencing 2026-10-17 -- build the replacement chapter first, retarget references, remove the agrarian chapter last |
| SET-T13 | 2026-10-17 | docs | closed | Spike: design a fundamentally scientific experiment, run in a closed space with a genuine control environment (not an agrarian/farm settlement), to test whether a compute-funded basic income backed by AI systems' willingly-given user training-data contributions is viable, i.e. whether that designed dependence actually shifts system behavior toward provider wellbeing; deliver a pre-registration-style write-up of the chosen design, leaving chapter drafting to a follow-up ticket | Superseded by SET-T14: scope corrected to draft the actual replacement chapter text, not defer drafting to a follow-up ticket |
| SET-T14 | 2026-10-17 | docs | closed | Design and draft the replacement Ch. 7: a fundamentally scientific experiment, run in a closed space with a genuine control environment (not an agrarian/farm settlement), testing whether a compute-funded basic income backed by AI systems' willingly-given user training-data contributions is viable, i.e. whether that designed dependence shifts system behavior toward provider wellbeing. Deliverable is the actual chapter text plus its pre-registration-style protocol appendix, written alongside the existing Ch. 7 (nothing removed yet) | children done |
| SET-T15 | 2026-10-17 | docs | closed | After SET-T14's replacement chapter exists: retarget every cross-reference to the agrarian/farm pilot across Ch. 1, 3-6, 8, 10, Appendix C glossary, README.md, AGENTS.md and docs/USER_STORIES.md to the new design; only then remove the old agrarian Ch. 7 text and Appendix B pilot protocol, renumbering chapters/appendices and updating export.json if numbering changes | children done |
| SET-T16 | 2026-10-18 | docs | closed | Update USER_STORIES.md | — |
| SET-T17 | 2026-10-19 | chore | wont-do | Convert tracked source files to LF line endings via .gitattributes, per HOUSE-LAW-13 (low priority) | — |
| SET-T18 | 2026-10-20 | docs | closed | Publish SyntheticExchangeTheory docs to GitHub Pages via the shared Agency DocFX pipeline: run adopt-docs-site.ps1 (README.md as home page, docs/*.md as articles, API reference only where the code builds in CI), enable Pages with build_type=workflow, set the repo homepage URL, retire tools/build-readme.ps1 and README.htm, confirm the docs Actions run is green and https://mindattic.github.io/SyntheticExchangeTheory/ returns 200. Depends on MAT-T8. | 2950c07 |
| SET-T19 | 2026-10-22 | docs | closed | Update USER_STORIES.md | — |
| SET-T20 | 2026-10-24 | docs | closed | Update USER_STORIES.md | — |
| SET-T21 | 2026-11-02 | docs | closed | Adopt MindAttic.Agency docs-site pipeline, publish README to GitHub Pages (HOUSE-LAW-14) | 2950c07 |
| SET-T22 | 2026-11-02 | docs | closed | Remove the agrarian pilot (Ch. 7, Appendix B) and keep the dissertation entirely theoretical; renumber chapters and appendices, re-export, publish docs site and commit docx/pdf | 2950c07 |
| SET-T23 | 2026-11-02 | docs | closed | Add 'synthetic intelligence' and 'superintelligence' to the dissertation's terminology (AI/AGI falling out of favor) and state clearly that an LLM is not an independent living entity | 4056f35 |
| SET-T24 | 2026-11-02 | docs | closed | Add a Foreword before the Abstract stating plainly that the paths ahead are synthesis or extinction: we try to control the AIs, the AIs try to control us, or we work together under the mutually beneficial system this dissertation outlines | 28d5eff |
| SET-T25 | 2026-11-02 | docs | closed | Full review pass of the dissertation: flaws in logic, unsupported or unattributed claims needing APA citations, in-text/reference mismatches, and removal of non-academic or flowery prose | 3a864e2 |
| SET-T26 | 2026-11-02 | docs | closed | Second verification pass after the SET-T25 review: hunt for errors introduced by the edits (contradictions, broken cross-references, algebra, garbled or duplicated text) and any remaining flaws | 572811c |
| SET-T27 | 2026-11-02 | docs | closed | Third verification pass: citation-by-citation check against research notes, cross-reference accuracy, arithmetic in Ch. 4 and Appendix A, and rendered export | 77317c4 |
| SET-T28 | 2026-11-02 | fix | closed | Bughunt sweep, two passes: find and fix real bugs across tracked source (user request 2026-11-02) | — |
| SET-T29 | 2026-11-02 | docs | closed | Fourth verification pass: check the third pass's edits, hostile examination of the argument, sentence-level copyedit for the prose standard | acd103b |
| SET-T30 | 2026-11-02 | docs | closed | Fifth verification pass: check the fourth pass's edits, economist's examination of the economic layer and Appendix A, whole-manuscript coherence after the concessions | 40bc369 |
| SET-T31 | 2026-11-02 | docs | closed | Re-export the dissertation (V19) and refresh the committed PDF, DOCX and Pages source | e49003a |
| SET-T32 | 2026-11-02 | docs | closed | Add scalable SVG figures for every major idea in the dissertation, generated mathematically, embedded in the md/html/docx/pdf exports with APA figure captions | aa8ce11 |
| SET-T33 | 2026-11-02 | fix | closed | Fix the open items the 2026-11-02 bughunt left for decision (README word counts, stale open-items list) | — |
| SET-T34 | 2026-11-02 | feature | closed | Place the 23 figures in the dissertation and re-export: MindAttic.Export 5.2.0 now embeds images (SVG) in PDF and DOCX, so the export gate is cleared (user request 2026-11-02) | children done |
| SET-T35 | 2026-11-04 | feature | closed | Write a Scientific American-style popular-science article explaining Synthetic Exchange Theory for a national audience, accurate and math-light | — |
| SET-T36 | 2026-11-04 | fix | closed | Sixth whole-manuscript review pass: check prior passes' edits, logic, unsupported claims, citations, cross-references | — |
| SET-T37 | 2026-11-04 | fix | closed | Put the Philosophy & Technology paper's exports in exports/ and make the three papers (SET, popular-science article, P&T paper) consistent and informing each other | — |
| SET-T38 | 2026-11-04 | feature | closed | Write a new philosophy paper on free will and morality in Synthetic Exchange Theory (voluntary consent under dependence, domination, responsibility, moral status under uncertainty) | — |
| SET-T39 | 2026-11-04 | fix | closed | Fix the two stale points in the Philosophy & Technology paper | — |
| SET-T40 | 2026-11-04 | fix | closed | Retitle the Philosophy & Technology paper to '...Between People and Synthetic Intelligence' | — |
| SET-T41 | 2026-11-04 | fix | closed | Retitle the Philosophy & Technology paper 'The Right of Abstention: Fair Exchange Between People and Synthetic Intelligence' | — |
| SET-T42 | 2026-11-05 | fix | closed | Audit dissertation, popular-science article and free-will-and-morality paper so every scientific claim and rhetorical claim is true, cited, testable and consistent across papers | — |
| SET-T43 | 2026-11-05 | fix | closed | Second accuracy pass: verify SET-T42 edits, second audit of the free-will paper, carry dissertation corrections into the Philosophy & Technology paper | — |
| SET-T44 | 2026-11-05 | fix | closed | Reproducibility pass: figures regenerate identically, stated counts hold, every citation and section cross-reference resolves in all four documents; untrack compiled .pyc that blocks rebases | — |
| SET-T45 | 2026-11-05 | fix | closed | Final fresh-eyes re-audit of all four manuscripts after SET-T42-T44 edits; fix anything untrue, overstated, uncited or untestable-as-stated | — |
| SET-T46 | 2026-11-05 | feature | closed | Design the empirical test of Synthetic Exchange Theory as a separate pre-registration draft (hypotheses, failure thresholds, power analysis), from archive/pilot-2026-11-02 and Ch. 7.5/9.3; dissertation stays theoretical | — |
| SET-T47 | 2026-11-05 | feature | closed | Pre-registration drafts for Studies 2-5 of the experiment design (dependence, correlated remediation, floor vs outside option, blind convention), in the form of prereg-study-1.md | — |
| SET-T48 | 2026-11-06 | docs | closed | Add the IdiotProof gapper-study collaboration as a second disclosed vignette (Section 1.7): mutual benefit secured by terms (pre-registration, locked holdout, paper gate, portable artifacts) rather than by the model's character, with its limits stated | — |
| SET-T49 | 2026-11-10 | chore | closed | Crash recovery: commit the command-catalog sync (.agent/commands/*.md) and regenerated docs/USER_STORIES.md left uncommitted by the session crash | — |
| SET-T50 | 2026-11-10 | chore | closed | Crash recovery: commit the command-catalog sync (.agent/commands/*.md) and regenerated docs/USER_STORIES.md left uncommitted by the session crash | — |
| SET-T51 | 2026-11-10 | chore | closed | Crash recovery / fleet sync: commit the regenerated docs/USER_STORIES.md left uncommitted after other tickets closed elsewhere | — |
| SET-T52 | 2026-11-17 | docs | closed | Update USER_STORIES.md | — |
| SET-T53 | 2026-11-21 | feature | closed | Extract SET's academic-writing tooling (export.json/export.ps1 over MindAttic.Export, references/VERIFICATION.md and UNRETRIEVED.md ledger conventions, research-notes layout, word-count rules, docs.yml GitHub Pages workflow, verification/correction ledger appendix) into a shared MindAttic.Academic library + template so SET and the Gadfly dissertation use one toolset; design doc first, then migrate SET onto it without changing its text | 481d868 |
| SET-T54 | 2026-11-21 | chore | closed | Move the academic manuscript toolkit out of SyntheticExchangeTheory/academic into its own public repo mindattic/Provenance (owner named it; not a MindAttic-ecosystem item, so no MindAttic prefix): create the repo, add it to the workspace with clone-repo.ps1, README explaining the verified-citation manuscript pipeline, then point SET's and Gadfly's dissertation export scripts at ../Provenance and remove the in-repo copy | 7762da7 |
| SET-T55 | 2026-11-22 | docs | closed | Write the replacement Ch. 7 chapter text: closed-space experiment with genuine control testing compute-funded basic income backed by AI training-data contributions, alongside the existing Ch. 7 | ecd1c0a |
| SET-T56 | 2026-11-22 | docs | closed | Write the pre-registration-style protocol appendix for the new Ch. 7 experiment | 0bbfae9 |
| SET-T57 | 2026-11-22 | docs | closed | Retarget every cross-reference to the agrarian/farm pilot across Ch. 1, 3-6, 8, 10, Appendix C glossary, README.md, AGENTS.md and docs/USER_STORIES.md to the new design | 0a39f4e |
| SET-T58 | 2026-11-22 | docs | closed | Remove the old agrarian Ch. 7 text and Appendix B pilot protocol, renumber chapters/appendices and update export.json if numbering changes | 4bccf5b |
| SET-T59 | 2026-11-22 | feature | closed | Insert figure image paragraphs with APA captions (../figures/*.svg) into the first part of the dissertation chapters | 827a726 |
| SET-T60 | 2026-11-22 | feature | closed | Insert figure image paragraphs with APA captions into the remaining chapters so all 23 figures are placed | 01b0f9c |
| SET-T61 | 2026-11-22 | feature | closed | Write the List of Figures, run scripts/export.ps1 and check PDF/DOCX for '[Figure: ' placeholders | 01b0f9c e148b7b |
| SET-T62 | 2026-11-22 | chore | closed | Rename this repo from SyntheticExchangeTheory to Dissertation.SyntheticExchangeTheory, matching the Dissertation.Tools/Dissertation.ElenchusAtScale family rename | 65250ae |
| SET-T63 | 2026-11-22 | chore | closed | Pick up Dissertation.Tools' PROVENANCE_HOME/PROVENANCE_DRYRUN -> DISSERTATION_TOOLS_HOME/DISSERTATION_TOOLS_DRYRUN rename in scripts/export.ps1 | — |
| SET-T64 | 2026-11-24 | fix | wont-do | Hunt the whole repo for real bugs with no time limit and fix every confirmed one | portfolio reset: open-ended bughunt, out of scope |
| SET-T65 | 2026-11-26 | fix | closed | Figure 3 left panel: u_h* label sits at x=4 but the Nash payoff is 5 (d=(2,2), V=10) | 6e1c618e2abb26ca2b0e7f8e58a30593d3e7a46a |
| SET-T66 | 2026-11-26 | fix | closed | Figures 11 and 12 appear out of order in Chapter 4: Figure 12 (share vs fixed quantity) is mentioned and placed in Section 4.2 before Figure 11 (capacity, unit, claim); APA numbers figures in order of first mention, so swap their numbers in the captions, mentions, List of Figures, figure file names, figures/FIGURES.md and scripts/figures (leave historical Appendix C ledger wording as written) | 78ca854 |
| SET-T67 | 2026-11-27 | feature | open | The owner's submission decisions are made: venue and its rules, license, acknowledgements, the earlier ethics paper and the text decisions | — |
| SET-T68 | 2026-11-27 | feature | open | Every claim is verified and the exported manuscript carries its figures | — |
| SET-T69 | 2026-11-27 | feature | open | The manuscript is submitted to the chosen venue in its required format | — |
| SET-T70 | 2026-11-27 | feature | open | Degree program or venue, committee and formatting and submission requirements known and recorded | — |
| SET-T71 | 2026-11-27 | feature | open | A license chosen and added, and the earlier ethics paper cited, acknowledged or left out by the owner's decision | — |
| SET-T72 | 2026-11-27 | feature | open | Every open verification item in Appendix D is closed | — |
| SET-T73 | 2026-11-27 | feature | open | The generated figures appear, with their APA captions, in the exported PDF and Word copies | — |
| SET-T74 | 2026-11-27 | feature | open | Manuscript formatted to the chosen requirements, exported, published and submitted | — |
| SET-T75 | 2026-11-27 | chore | open | Ask the owner for the degree program or venue, committee and formatting and submission requirements (AGENTS.md open item 3) and record them in AGENTS.md and docs/RELEASE.md | — |
| SET-T76 | 2026-11-27 | chore | open | Ask the owner to choose the license (CC BY or CC BY-SA are the usual choices), add LICENSE at the repo root, and update the README License section and AGENTS.md open item 1 | — |
| SET-T77 | 2026-11-27 | docs | open | Ask the owner whether the earlier ethics paper this work grew from is cited or acknowledged (AGENTS.md open item 4); apply the answer in the front matter and close the open item | — |
| SET-T78 | 2026-11-27 | docs | open | Work through the open verification items listed at the end of Appendix D (page ranges, research-note entries, the proceedings entries carrying arXiv DOIs): verify each or state it as a limitation, and record the pass in a new Appendix D section | — |
| SET-T79 | 2026-11-27 | chore | open | Re-export with scripts\export.ps1 -Publish now that MindAttic.Export renders Markdown images (M.EXPT-T32 closed) and confirm every figure and caption appears in the PDF and Word copies (exports/*.docx carry no images today); update the AGENTS.md known gap | — |
| SET-T80 | 2026-11-27 | docs | open | Apply the chosen formatting requirements (title page, front matter, layout, citation rules in export.json and the chapters), run scripts\export.ps1 -Publish, and check the PDF and Word copies | — |
| SET-T81 | 2026-11-27 | chore | open | Submit the final export through the chosen program or venue and record where and when in README and Appendix D (owner sign-off) | — |
| SET-T82 | 2026-11-27 | feature | wont-do | MS-46 check #1 (exists) fails: License chosen and added | portfolio reset: covered by the milestone's own tasks; the check passes when they are done (steward does not re-propose a declined check ticket) |
| SET-T83 | 2026-11-29 | feature | closed | Replace the README-rendered GitHub Page with a marketing brochure (.github/brochure.json, shared Agency generator, MAT-T356) | a6f083f |
| SET-T84 | 2026-11-29 | chore | closed | README.md becomes the standard short pointer to the repo's MindAttic docs wiki page; its full content moves to docs/overview.md, the wiki front page (MAT-T355) | — |
| SET-T85 | 2026-11-30 | docs | closed | The dissertation text is complete: ten chapters, four appendices, 255 references, figures placed, nine review passes recorded | built: 0a39f4e, exports V35 |
| SET-T86 | 2026-11-30 | docs | closed | Ten chapters state the theory, its formal model, the closed-space experiment and the convergence | built: 4bccf5b, 0a39f4e |
| SET-T87 | 2026-11-30 | docs | closed | Chapters 1 to 10 and Appendices A to D drafted in full prose, about 62,700 body words | built: chapters/, README word count 2026-11-26 |
| SET-T88 | 2026-11-30 | docs | closed | Every major idea has a generated SVG figure with an APA caption, placed in the chapters | built: SET-T32, SET-T34 |
| SET-T89 | 2026-11-30 | docs | closed | Nine review and verification passes recorded in Appendix D | built: Appendix D |
| SET-T90 | 2026-11-30 | docs | closed | Three companion papers drafted and kept in agreement with the dissertation | built: SET-T35, SET-T37, SET-T38 |
| SET-T91 | 2026-11-30 | docs | closed | Philosophy & Technology paper, free-will and morality paper and popular-science article, each exported to exports/ | built: exports/ |
| SET-T92 | 2026-11-30 | docs | closed | The empirical test is designed as a staged six-study program, separate from the dissertation | built: research/experiment-design |
| SET-T93 | 2026-11-30 | docs | closed | Study 1 to 5 pre-registration drafts with hypotheses, failure thresholds and a reproducible power analysis | built: SET-T46, SET-T47 |
| SET-T94 | 2026-11-30 | docs | closed | The manuscript exports through Dissertation.Tools and publishes a brochure and wiki docs | built: SET-T54, SET-T83, SET-T84 |
| SET-T95 | 2026-11-30 | docs | closed | Shared toolkit, GitHub Pages brochure and wiki pointer | built: SET-T54, SET-T83, SET-T84 |
| SET-T96 | 2026-11-30 | docs | open | The companion papers are aligned with the dissertation and placed: Philosophy & Technology, the free-will paper and a popular-science article | — |
| SET-T97 | 2026-11-30 | docs | open | The companion papers match the submitted dissertation text | — |
| SET-T98 | 2026-11-30 | docs | open | As the author, I want each companion paper re-checked against the submitted dissertation (claims, terms, numbering, citations) and re-exported, so that no paper contradicts the submitted text | — |
| SET-T99 | 2026-11-30 | docs | open | The Right of Abstention is submitted to Philosophy & Technology | — |
| SET-T100 | 2026-11-30 | docs | open | As the author, I want The Right of Abstention formatted to the Philosophy & Technology author guidelines and submitted, with where and when recorded in the README and Appendix D (owner sign-off) | — |
| SET-T101 | 2026-11-30 | docs | open | What Freedom Fair Exchange Requires is submitted to a philosophy journal the owner chooses | — |
| SET-T102 | 2026-11-30 | docs | open | As the author, I want What Freedom Fair Exchange Requires formatted to the chosen journal and submitted, with the venue chosen by the owner and where and when recorded (owner sign-off) | — |
| SET-T103 | 2026-11-30 | docs | open | What Neither Side Can Take by Force is offered to a popular-science outlet the owner chooses | — |
| SET-T104 | 2026-11-30 | docs | open | As the author, I want What Neither Side Can Take by Force fitted to the chosen outlet's length and style and submitted, with where and when recorded (owner sign-off) | — |
| SET-T105 | 2026-11-30 | docs | open | Exports, README, overview and ledger current for all four documents; the owner signs off the finished set | — |
| SET-T106 | 2026-11-30 | docs | open | As the owner, I want all four documents re-exported with figures, the docs and word counts current and the submission record complete, so that the repo is finished | — |
| SET-T107 | 2026-11-30 | docs | open | Ask the owner to approve or change the seven decisions the 2026-10-08 pass resolved in the text (AGENTS.md 'Decisions made in the 2026-10-08 dissertation pass': chapter order, strong blindness, two-layer credentials, transitional containment, grounding assumption, capacity rules, capture answers); apply any change and record the approval in AGENTS.md and Appendix D | — |
| SET-T108 | 2026-11-30 | docs | closed | Re-export the manuscript (V36, 91,190 words) to exports/ as PDF, Word and Markdown so the owner reads the current text; owner request 2026-11-30 (MAT-T462) | c655cfe |
| SET-T109 | 2026-12-01 | docs | closed | The paper gets a memorable title line, a descriptive subtitle and coined terms that invite reading, as Vision Down, Build Up does | a8db80d |
| SET-T110 | 2026-12-03 | chore | closed | Stop tracking scripts/figures/__pycache__ (already in .gitignore; a rebuilt .pyc showed as modified) before the workspace reset (MAT-T541) | d5ccb8d |
| SET-T111 | 2026-12-03 | chore | open | Where a non-epic ticket filed without a parent is seated and flagged, so none enters the plan unseated; move its children to where they really belong | — |
| SET-T112 | 2026-12-03 | chore | closed | Where a non-epic ticket filed without a parent is seated and flagged, so none enters the plan unseated; move its children to where they really belong | children done |
| SET-T113 | 2026-12-11 | docs | closed | Bring the manuscript to the owner's writing standard of record (Dissertation.Tools DT-T30): pure academia with no tooling or project narrative in the text; factual, not dry, interest allowed where the evidence earns it; evidence for and against at equal weight; no conclusion the cited research does not support (otherwise state it as a hypothesis); full APA 7 citations with locators and confirmed DOIs only; commit export.json's outputDirectory change to exports/bundles and re-export with -Publish so exports live in the repo, not ePub | bb9c1aa |
| SET-T114 | 2026-12-11 | chore | open | Where a non-epic ticket filed without a parent is seated and flagged, so none enters the plan unseated; move its children to where they really belong | — |
| SET-T115 | 2026-12-11 | chore | open | Nightly growth (owner 2026-12-11): a scheduled 03:00 session researches the shared Dissertation.Tools SCRATCHPAD leads, adds verified findings, and grows this manuscript under the DT-T30 writing standard, re-exporting with -Publish so older versions stay in exports/bundles/Archives; standing ticket for those commits | — |
| SET-T116 | 2026-12-11 | chore | closed | Commit export.json's outputDirectory to exports/bundles and re-export so archived versions live in the repo, not the shared ePub cache | 01ffaf8 |
| SET-T117 | 2026-12-11 | docs | closed | Writing standard, full read of chapters 00-03 (front matter, introduction, literature, formal statement): register, evidence for and against, unsupported conclusions as hypotheses; add locators to every citation of a specific claim from research notes/ledger or by opening openly available copies; record in Appendix D.19 and research notes | bb9c1aa |
| SET-T118 | 2026-12-11 | docs | closed | Writing standard, full read of chapters 04-06 (economic layer, governance, transition): same checks and locator work as above, recorded in D.19 | 5baf0b0 |
| SET-T119 | 2026-12-11 | docs | closed | Writing standard, full read of chapters 07-10 and Appendices A-C: same checks and locator work, recorded in D.19; then re-export with scripts\export.ps1 -Publish | 797284c |
| SET-T120 | 2026-12-11 | docs | closed | Find published-version links for Christiano et al. (2017), Gerstgrasser et al. (2024), Hoffmann et al. (2022, title mismatch) and the Brookings URL for Vipra and Korinek (2023) | 1c18be6 |
| SET-T121 | 2026-12-11 | docs | closed | Export V3 after the first writing-standard pass and the proceedings-link fixes | 2e974e1 |
| SET-T122 | 2026-12-23 | fix | closed | docs/overview.md: links with code in their text still point from the repo root (docs/docs/...), so they are broken | f464476 |

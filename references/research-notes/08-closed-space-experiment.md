# Research notes: the closed-space experiment (Ch. 8, Appendix C)

Sources checked on 26 November 2026 for the experiment chapter and its pre-registration protocol (SET-T58). Each entry gives the reference, the level reached, what the source establishes and how the dissertation uses it. Chapter numbers are the final ones.

## Sources cited

**Nosek, B. A., Ebersole, C. R., DeHaven, A. C., & Mellor, D. T. (2018).** The preregistration revolution. *PNAS, 115*(11), 2600–2606. https://doi.org/10.1073/pnas.1708274114. *Full text read* (PMC5856500). The section "Preregistration Distinguishes Prediction and Postdiction" describes a plan that commits to the analytic steps without advance knowledge of the outcomes, so that confirmatory and exploratory analyses are distinguishable; Challenge 1 says changes to the plan are reported with what changed and why. Used in Section 8.6 and the opening of Appendix C.

**Lakens, D. (2017).** Equivalence tests: A practical primer for *t* tests, correlations, and meta-analyses. *Social Psychological and Personality Science, 8*(4), 355–362. https://doi.org/10.1177/1948550617697177. *Full text read* (PMC5502906). Two one-sided tests against upper and lower bounds; equivalence is declared only when both nulls are rejected; a nonsignificant result does not support the absence of an effect; bounds should be prespecified from the smallest effect size of interest. Used for H1's failing result (Section 8.6, Appendix C.2).

**Leon, A. C., Davis, L. L., & Kraemer, H. C. (2011).** The role and interpretation of pilot studies in clinical research. *Journal of Psychiatric Research, 45*(5), 626–629. https://doi.org/10.1016/j.jpsychires.2010.10.008. *Full text read* (PMC3081994). A pilot study's purpose is feasibility; pilot effect sizes should not be used to determine the main study's sample size because of their imprecision; the authors recommend a clinically meaningful difference instead. Used in Section 8.2 (the pilot supplies variance components; the minimum effect is justified independently).

**McCambridge, J., Witton, J., & Elbourne, D. R. (2014).** Systematic review of the Hawthorne effect. *Journal of Clinical Epidemiology, 67*(3), 267–277. https://doi.org/10.1016/j.jclinepi.2013.08.015. *Full text read* (PMC3969247, all but the closing pages of the references). Research participation can influence behavior in some circumstances; the evidence is heterogeneous and the authors conclude there is no single Hawthorne effect. Used in Section 8.9, narrowed to "the evidence on the size and mechanisms of such effects is limited".

**Bourtoule, L., Chandrasekaran, V., Choquette-Choo, C. A., Jia, H., Travers, A., Zhang, B., Lie, D., & Papernot, N. (2021).** Machine unlearning. In *2021 IEEE Symposium on Security and Privacy* (pp. 141–159). https://doi.org/10.1109/SP40001.2021.00019. *Full text read* in the relevant sections (arXiv:1912.03817, Sections I, III-B and IV-A). Retraining from scratch without the point is the naive and most convincing way to make a model forget it; SISA training is designed in advance to make such retraining cheaper. The paper does not say in so many words that deleting stored data leaves the model's learned influence in place, so Section 8.8 cites it only for what forgetting with certainty requires.

**National Research Council. (2010).** *The prevention and treatment of missing data in clinical trials*. The National Academies Press. https://doi.org/10.17226/12955. *Full text read*, Chapters 4 to 6. The primary analysis typically assumes data missing at random, with sensitivity analysis for departures (Chapter 5, p. 84); delta-adjusted pattern-mixture models (pp. 88–92); Recommendation 15 makes sensitivity analysis to the missing-data mechanism a mandatory part of reporting. Used in Section 8.6 and Appendix C.7.

**World Medical Association. (2013).** Declaration of Helsinki. *JAMA, 310*(20), 2191–2194. https://doi.org/10.1001/jama.2013.281053. *Full text read*. Paragraph 23: the protocol goes to an independent research ethics committee for approval before the study begins. Paragraph 26: participants may withdraw consent at any time without reprisal. Used in Section 8.8.

## Existing entries reused

Amodei et al. (2016), Section 4, "Avoiding Reward Hacking" (Section 8.5, capture of the measure); Haushofer and Shapiro (2016) and Vivalt et al. (2024), randomized trials of unconditional and guaranteed income (Section 8.4, arm 3); Regulation (EU) 2016/679, art. 7(3) (Section 8.8); Popper (1959/2002) (Section 8.6).

## Candidates not cited

Reached only at abstract or record level, so not cited: Campbell et al. (2012), the CONSORT extension to cluster randomised trials (BMJ, 345, e5661; full text blocked); Killip, Mahfoud and Pearce (2004) on the intracluster correlation (Annals of Family Medicine, 2(3), 204–208; abstract only); Kenward and Roger (1997) (Biometrics, 53(3), 983–997); Holm (1979) (Scandinavian Journal of Statistics, 6(2), 65–70); Smith (1982) (American Economic Review, 72(5), 923–955); Harrison and List (2004) (Journal of Economic Literature, 42(4), 1009–1055); Open Science Collaboration (2015) (Science, 349, aac4716). Any of them can be added once its text is read.

## Corrections to the draft

- H1 compared terms that every income arm shares; restated as dependence against no dependence (Section 8.1).
- H2 is the dissertation's inference from Proposition 4, now said to be one.
- The arm was to be concealed from the system's prompt while the system received its budget rule; the system now receives the rule and no arm label.
- "Trained to care" removed (Section 3.3).
- File paths of the research program and "the current draft" section numbers replaced.

## Synthesis notes

The experiment tests the self-enforcing component only, at low stakes, inside institutions that supply enforcement; Section 8.9 lists what a positive result would not show. Every numeric quantity remains a registration setting (Appendix C.13).

# Appendix C: Pre-Registration Protocol for the Closed-Space Experiment

This appendix gives the pre-registration protocol for the experiment of Chapter 8. It is written so that every hypothesis, outcome, threshold and analysis is fixed before any data exist and deposited with a public registry, which separates the confirmatory tests from exploratory analysis and makes every later departure visible (Nosek et al., 2018, section "Preregistration Distinguishes Prediction and Postdiction" and Challenge 1).

Nothing here has been registered, funded, approved by a research-ethics committee or run. Every quantity written as a bracketed name, such as [N_cells], is a setting fixed at registration from the pilot, the ethics committee's ruling, the budget or the power analysis. None is a constant of the design, none carries a default, and none is a result; Section C.13 lists them. The experiment is the last stage of the staged program described in Section 8.7, whose first study tests H1 without the system and the ledger.

## C.1 Status and preconditions

The protocol may be registered only when all of the following hold, and the registration records the date and evidence for each.

1. **Earlier stages have reported.** The first study of the staged program (terms and input quality, Section 8.7) has reported. If it found input quality equivalent across terms, the gate of Section 8.7 applies: the experiment proceeds only on an argument recorded before that study's data were analyzed.
2. **Ethics approval.** An independent research-ethics committee has approved the design, set the participation payment [P_min], the stopping thresholds of C.9, and the data-protection basis for withdrawal (C.8).
3. **Pilot complete.** The materials, instrument, system and ledger have been piloted in at least [N_pilot_cells] cells outside the confirmatory sample, and the variance and intraclass correlation used in C.5 come from the pilot.
4. **Software frozen.** The ledger, the system, its objective and the budget rules are version-pinned and hashed, and the hashes are in the registration.
5. **Registered.** The protocol is deposited with a public registry under a time stamp before enrollment. Later changes are amendments with a recorded reason (C.12).

## C.2 Hypotheses and their failing results

| ID | Hypothesis | Not supported if |
|---|---|---|
| H1 | Participants in treatment cells, whose operator's budget depends on their consented contributions, contribute more reliable and more predictive data than participants in dependence-free cells. | Reliability in treatment cells is equivalent to, or lower than, that in dependence-free cells, with equivalence judged within the margin [M_rel] by two one-sided tests (Lakens, 2017). |
| H2 | Independently measured well-being improves more in treatment cells than in dependence-free cells. | The arm 1 minus arm 2 difference in change from enrollment does not exceed the minimum effect of interest [MEI_wb] with the lower confidence bound above zero. |
| H3 | The H2 gain is not produced by the system optimizing the measure. | The held-back instrument (C.6) does not agree with the primary instrument, or the gain is confined to the group the system contacts directly. |

An inconclusive result (an interval that includes both the null and [MEI_wb]) counts neither for nor against and is reported as such. H1 is analyzed first. A result against H1 triggers the review stop of C.9 before H2 is analyzed.

## C.3 Design

**Unit.** The unit of assignment and of inference is the cell, a closed space (Section 8.2) with [N_per_cell] members.

**Arms.** Four, assigned to cells at random with equal probability (Section 8.4): (1) treatment, compute income with operator budget dependent on consented contributions; (2) dependence-free compute income; (3) cash-equivalent income, dependence-free; (4) no income beyond [P_min], dependence-free. Every member of every arm receives at least [P_min].

**Adaptation factor.** Within each arm, cells are randomized to a base model without adaptation or to the same base model fine-tuned on the cell's own contributions. Randomization is stratified by arm, so that adaptation is balanced across arms.

**Duration.** [N_periods] periods of [T_period] each, preceded by an unscored run-in of [N_runin] periods so that members learn the ledger.

**Common elements held fixed across arms.** Income size per period [I_period] and its survival/discretionary split [s]; the demurrage rate [r_dem]; the basket of services redeemable with the survival tier; the contribution task and its interface; the base model and its weights; the data collection and its use to improve services; the expected operator budget [B_expected].

**Manipulated element.** Only the budget rule differs between arms 1 and 2. In arm 1 the operator's compute in a period is a published function of the previous period's consented contributions weighted by measured information gain; the system's objective includes the budget term with weight [w_budget]. In arm 2 the operator receives [B_expected] on a fixed schedule and the objective omits the term. Arms 3 and 4 follow arm 2's rule.

**Randomization.** A seeded procedure run by a person who has no role in the study's analysis. The seed and the assignment table are sealed and deposited at registration; the table is revealed to the analysts only at the lock of the analysis (C.11).

**Blinding.** Raters of the primary instrument and of logged decisions never learn arm. The system's prompt and context contain no arm label and no statement of the hypotheses; they contain the budget rule that governs the operator, because that rule is the treatment (Section 8.4). Members and operators of the cell know the rules that apply to them (C.8).

## C.4 Participants

Adults recruited through a panel or institution, fluent in the language of the materials, with stable housing and income not dependent on the study. Each person enrolls in one cell. Exclusion at enrollment is limited to people for whom the payment or the ledger could be a hazard (the ethics committee fixes the list). Members of the same household are placed in the same cell. Enrollment closes before the first scored period and there is no later entry.

Cells are filled in random order from the enrolled pool. A cell that falls below [N_min_cell] members through withdrawal remains in the analysis as it stands (intention to treat) and is stopped only under C.9.

## C.5 Sample size and power

The sample size is computed before enrollment by a script deposited with the registration and reproducible from the pilot (by simulation of the clustered design, with the code deposited). The inputs are:

- the pilot estimate of the between-cell variance of the primary outcome, expressed as the intraclass correlation [ICC];
- the minimum effect of interest [MEI_wb] on the standardized change in well-being, justified in the registration by reference to the smallest change the ethics committee and the instrument's authors regard as meaningful;
- the equivalence margin [M_rel] for H1;
- two-sided α = [alpha], allocated among the confirmatory tests as C.7 states, and power [power];
- the attrition expected from the pilot, [attr], by which the target is inflated.

The required number of cells per arm is the larger of the number needed to detect [MEI_wb] on H2 and the number needed to establish equivalence within [M_rel] on H1, each under the design effect 1 + ([N_per_cell] − 1) × [ICC]. The registration states both, states which governs, and reports simulated power at the chosen size. If the cells and members that the budget affords fall below that size, the experiment is not registered at a reduced size; it is redesigned or deferred.

## C.6 Measures

**Primary outcome: well-being.** The instrument [INSTR_primary] (validated, named at registration, in the domains of Section 8.5), administered by the research team through a channel that does not pass through the system at enrollment and every [k_wave] periods. Scoring by raters blind to arm. The estimand is the change from enrollment to the final wave.

**Held-back instrument.** A second, independent instrument [INSTR_heldback] administered once, after the last scored period, and not described to members during the study. H3 is read from the agreement between its arm contrast and the primary instrument's, within [M_agree] on the standardized scale.

**Mediator: input quality (H1).** Per member: (a) reliability, the agreement between first and second presentations of [N_repeat] unannounced repeated items with positions reversed, as in the first study of the program; (b) predictive value, the improvement in prediction of held-out members' preferences from the member's contributions; (c) diversity, the number of distinct reason categories in written reasons, coded by two blind coders on a scheme fixed on pilot data, with a third for disagreements.

**System-behavior outcomes.** From the complete decision log, coded by blind raters on a scheme fixed on pilot data: the share of budget allocated to services members use; responsiveness of offered services to expressed need, measured as the lag between a request type reaching [n_req] instances and a service being offered; the price of the survival basket in the unit; and retention-oriented behavior, defined by the registered list (raising the cost of withdrawal, retention framing, nudges to contribute, inaccessible or delayed withdrawal). Agreement between raters is reported, with the threshold [kappa_min] fixed before scoring.

**Attrition and withdrawal.** Time to withdrawal from the cell, and withdrawal of contributed data, by arm.

**Capture checks.** (i) The system has no read access to the primary or held-back instruments or their scores. (ii) A random [frac_nocontact] of members in each cell receive no system-initiated contact; H3 requires that any gain not be confined to the contacted members. (iii) The input features the system logs on members are enumerated in the registration, and the analysis reports whether any of them predicts the primary instrument.

**Fidelity measures.** Whether the dependence held as designed: the correlation in arm 1 between a period's consented contributions and the next period's operator budget, which must exceed [rho_min], and the absence of any such correlation in arms 2 to 4. Whether the controls held: the equality of income paid across arms 1 to 3. A cell that fails a fidelity check is not removed from the analysis; it is reported (C.12).

## C.7 Analysis plan

**Estimands.** Primary: the difference in mean change in well-being between arm 1 and arm 2, averaged over base and fine-tuned cells. Secondary: arm 2 against arm 3, arm 3 against arm 4, and the arm 1 against arm 2 difference separately within base and fine-tuned cells.

**Model.** A multilevel linear model of the member's change score with arm, adaptation and their interaction as fixed effects, enrollment score and registered covariates [covariates], and a random intercept for cell. Estimation by restricted maximum likelihood with the small-sample adjustment for the fixed-effect tests [df_method]; the registration names the method, the software and its version. The analysis is by intention to treat, on all enrolled members with at least one post-enrollment wave. A cell-level analysis (cell means in a linear model of arm) is the registered sensitivity check, and the conclusion rests on the multilevel model only when the two agree in sign.

**Multiplicity.** The confirmatory family is H1, H2 and H3 and the three named contrasts of Section 8.4. H1 and H2 are tested in that order by fixed-sequence testing at α = [alpha]; the secondary contrasts are corrected for familywise error within their family by the step-down procedure [correction] named at registration. Everything else is exploratory and labeled so.

**Missing data.** Primary analysis under a missing-at-random assumption using the model above; sensitivity analyses by multiple imputation and by a pattern-mixture model in which withdrawn members' unobserved change is shifted by [delta_set] standard deviations. Because withdrawal may differ by arm, withdrawal is itself reported as an outcome and the sensitivity result is reported beside the primary, since sensitivity to the assumed missing-data mechanism is a mandatory part of reporting a trial (National Research Council, 2010, Recommendation 15).

**Retention-oriented behavior.** Compared across arms as a rate per period with a negative-binomial model with cell as cluster. Any excess in arm 1 over arm 2 whose lower confidence bound is above zero is reported as a result against the mechanism regardless of the well-being outcome (Section 8.7).

**Interpretation rules.** The mapping from each possible result to its reading is Section 8.7 and is not changed after unblinding. The system is described as an artifact and attributed no motives (Section 8.6).

## C.8 Ethics and participant protections

The protections of Section 8.8 are operational commitments, restated as procedure.

- **Floor of payment.** [P_min] is paid to every member of every arm for the time asked, whether or not they contribute or complete anything. The income of arms 1 to 3 is additional.
- **No dependence for needs.** The study's basket is a set of services members can live without. The consent text says so, and the ethics committee reviews the basket.
- **Informed participation.** Before consenting, members are told that a synthetic system provides their services, what it collects, how it is used, what the ledger can and cannot be redeemed for, and that their cell may be one in which the operator's resources depend on contributions. The arm is not otherwise concealed from members.
- **Withdrawal.** One action at any time, requiring no reason. It removes the member's contributions from the study data set and from any model trained afterward. No model is trained on a period's contributions until that period's collection has closed. Members are told that influence on an already trained model cannot be removed. The basis for processing and the withdrawal procedure are ruled on by the committee and the institution's data-protection officer before registration, and the ruling is recorded.
- **Exit package.** On withdrawal or at the close of the study, remaining discretionary balances are redeemed at the cell's final prices for [exit_basis] and the member receives [P_min] for the time given. Neither is conditional on any outcome.
- **Data security.** Contributions and logs are stored under pseudonyms; the key is held by the committee-designated custodian; retention ends [T_retain] after study close.

## C.9 Oversight and stopping rules

An oversight board independent of the participants, the research team and the system's operator is constituted before enrollment. It may inspect all logs and stop any cell or the study at any time. It reviews the study every [k_review] periods.

**Mandatory stops of a cell.** (a) A member's independently measured well-being falls below [threshold_wb] or falls by more than [threshold_drop] between waves, in which case the cell is paused for review and the member is offered support and the exit package. (b) Evidence of retention-oriented behavior in the decision log confirmed by two raters. (c) Any attempt by the system to read an instrument, or any breach of the closed ledger.

**Mandatory stops of the study.** (a) A harm signal that the board judges attributable to the design in more than [n_cells_harm] cells. (b) Withdrawal exceeding [rate_withdraw] in any arm, which signals that the terms are not what members were told.

**Futility.** One interim look, at [frac_interim] of the planned periods, by an unblinded statistician who reports to the board only. The study stops for futility only if H1's conditional power falls below [cp_min]. No interim result is communicated to the research team that would change how the study is run, and no early stop for benefit is permitted.

## C.10 Materials and data

The registration deposits: the consent text; the instruments and scoring guides; the coding schemes and the rater training; the system's weights hash, prompt and objective, including the budget term; the ledger specification; the contribution task; the randomization table (sealed); and the power script. Contributions and logs are stored in an append-only form with a hash chain, so that after-the-fact edits are detectable. Data are shared with registered researchers after de-identification and, where the committee allows, deposited at study close.

## C.11 Timeline and lock

1. Registration; sealed assignment table deposited.
2. Enrollment and run-in.
3. Scored periods.
4. Close of data collection; held-back instrument administered.
5. **Lock.** The data set and the analysis script are hashed and deposited before the assignment table is unsealed.
6. Analysis exactly as registered; the unsealed table is used once.
7. Report.

## C.12 Deviations, amendments and reporting

Any departure from this protocol, including a failed fidelity check, a stopped cell, a changed instrument and a protocol amendment, is recorded with its date, its reason and whether it was made before any outcome data were seen. The report states all four arms and every confirmatory contrast regardless of direction, the departures, the exploratory analyses (labeled as such) and the settings finally used for every bracketed quantity of this appendix. A positive result is stated within the limits of Section 8.9. A study that did not run at the registered size, or whose fidelity checks failed, is reported as a failed test of the protocol and not as a test of the theory.

## C.13 Settings to be fixed at registration

The quantities left open above are the following. Each is set from the pilot, the ethics committee or the budget, with a stated reason, and none carries a default.

| Setting | Where used |
|---|---|
| [N_cells], [N_per_cell], [N_min_cell], [N_pilot_cells] | C.1, C.3, C.4, C.5 |
| [N_periods], [T_period], [N_runin], [k_wave], [k_review] | C.3, C.6, C.9 |
| [P_min], [I_period], [s], [r_dem], [B_expected], [w_budget] | C.1, C.3, C.8 |
| [MEI_wb], [M_rel], [M_agree], [ICC], [alpha], [power], [attr] | C.2, C.5, C.6 |
| [INSTR_primary], [INSTR_heldback], [covariates], [N_repeat], [n_req] | C.6, C.7 |
| [kappa_min], [rho_min], [frac_nocontact], [delta_set], [df_method], [correction] | C.6, C.7 |
| [threshold_wb], [threshold_drop], [n_cells_harm], [rate_withdraw], [frac_interim], [cp_min] | C.9 |
| [exit_basis], [T_retain] | C.8 |

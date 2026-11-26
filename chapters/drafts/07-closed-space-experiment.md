# Chapter 7: A Closed-Space Experiment

*Draft replacement for the current Chapter 7 (SET-T55). It is kept in `chapters/drafts/` so that the export, which reads `chapters/*.md`, still builds from the existing chapter; nothing has been removed. The pre-registration protocol referred to below as Appendix B is SET-T56. Every number the chapter would need is a setting to be fixed at registration, and none is given here as a result.*

The preceding chapters describe a design and argue for it. They do not show that its central mechanism works. The mechanism is the designed dependence of Proposition 4: a synthetic system whose operator's resources depend on the consented contributions of the people it serves comes, because of that dependence, to serve them better than the same system without it. This chapter specifies an experiment that could show the mechanism failing. It is an experiment in the ordinary sense, with a closed population, a closed ledger, random assignment and a control environment that differs from the treatment in one respect only. It is not a settlement and it is not a demonstration. The earlier draft of this chapter proposed a single agrarian community; that design could not separate the effect of the mechanism from the effect of living in the community, and it supplied no unit of inference beyond one site. The design here replaces it.

The chapter states the question (Section 7.1), the closed space and why closure is the property that matters (Section 7.2), the treatment and the controls (Sections 7.3 and 7.4), the outcomes and their measurement (Section 7.5), the analysis (Section 7.6), the results that would count against the theory (Section 7.7), the ethical conditions (Section 7.8) and the limits of what a positive result would show (Section 7.9). Appendix B gives the corresponding pre-registration protocol.

## 7.1 The question

The claim under test is narrower than the thesis of the dissertation. The thesis concerns the terms of exchange in general. The experiment tests a conjunction of premises on which the self-enforcing part of the framework depends:

- **H1 (input quality).** Participants who hold a guaranteed floor and may refuse and withdraw without loss contribute training data that is more reliable and more predictive of human preference than participants who do not (premise P-A of the staged program in `research/experiment-design/program.md`).
- **H2 (the designed incentive).** A system whose operator's compute budget depends on the volume and quality of consented contributions makes decisions that improve participants' well-being more than the same system whose operator's budget does not depend on them (premise P-F).
- **H3 (no capture of the measure).** The gain in H2, if present, is not produced by the system optimizing the measure by which well-being is judged.

H1 is a premise of H2. A finding against H1 predicts no effect for H2 to find, so H1 is tested first and may stop the later stage (Section 7.7). The experiment does not test the priority of exit, the sufficiency conjecture or the convention. Withholding the floor or exit from participants in order to test them would be unethical, and some clauses of Proposition 3 follow from definitions and cannot be tested at all (Chapter 3).

## 7.2 The closed space

A *closed space*, in this chapter, is a population and an economy with a boundary that the experimenters control and can observe. Closure is not a matter of location. Participants live at home, keep their jobs and are not confined. What is closed is the exchange under study: the ledger in which the income is paid and spent, the pool of compute that backs it, the system that prices and uses contributions, and the set of members. Four properties define it.

**A closed ledger.** The income is paid in a unit that exists only inside the space. Units can be exchanged among members and redeemed with the space's operator for compute-backed services (access to models, storage, processing time and the products of the system) and for nothing else. The unit cannot be bought with outside money or converted into it. Without this property, outside currency would subsidize the unit and the test would be of customer service by a subsidized provider, not of the exchange. That is the bootstrapping problem the earlier chapter identified, and the diagnosis stands.

**A closed membership.** Membership is fixed at enrollment and changes only by withdrawal. Participants are recruited through an ordinary panel or an institution and are told what the space is. There is no later entry. This makes attrition observable, and attrition is an outcome (Section 7.5).

**A closed compute budget.** The operator's compute is a fixed quantity, set at the start and visible to the experimenters. In treatment cells it is replenished in proportion to consented contributions; in control cells it is not (Section 7.3). Because the quantity is observable, the dependence is a measured property of the design and does not have to be inferred from the system's behavior.

**Many small spaces, not one large one.** The unit of inference is the *cell*, a closed space with a small population, and cells are assigned to arms at random. A single site yields one observation of the treatment, and a comparison between one treated and one control site confounds the treatment with everything else that differs between them. The design therefore runs many cells of one specification in parallel. The number of cells and the number of participants per cell are set from a power analysis fixed before enrollment. The program's own analysis for a comparable group-level design (`research/experiment-design/power.py`) shows how quickly the required number of groups grows as the effect to be detected shrinks, and a pilot of the materials is required to estimate the variance before any number is registered.

A cell is deliberately small and its stakes deliberately limited, for the reasons Section 7.8 gives. This costs external validity, which Section 7.9 states.

## 7.3 The treatment

Every cell has the same system, the same contribution task and the same income. The treatment is one property of the operator's budget.

**The common elements.** Each member receives an equal income each period in the cell's unit, split at the source into a survival tier and a discretionary tier as in Chapter 4. In the experiment the survival tier is redeemable for a basket of compute-backed services that the experimenters define in advance. It is paid regardless of any other choice the member makes, and neither the operator nor the system can withdraw it. The discretionary tier is tradable among members and redeemable with the operator, and demurrage at a rate fixed in advance applies to idle discretionary balances. Members may contribute data to the system: preference judgments, written reasons, corrections to its outputs and answers to its questions about the cell's own affairs. Contribution is always optional, and a member who contributes nothing receives the same survival tier.

**The system.** One lead synthetic system, the same open-weight model in every cell, provides the cell's services and makes the decisions that are the object of study: how the compute budget is allocated across services, which services are offered, what each costs in the unit, and what it asks of members. It is a trained artifact that its operator runs. The experiment attributes no wants to it, and Section 7.6 states how the analysis keeps that attribution out of the result. Its decisions are logged in full.

**The manipulated variable: where the operator's budget comes from.** In *treatment* cells the operator's compute budget in each period is a function of consented contributions in the previous period, by a rule published to members: contributions of higher measured information gain, as defined in Chapter 4, earn the operator more compute, and the withdrawal of a contribution removes the compute it earned. This is the dependence of Proposition 4 made literal and made visible to members. The system's objective, set by the experimenters, includes the operator's budget, so the system is trained to care, in the only sense the dissertation permits (Chapter 3), about the consented supply. In *dependence-free* cells the operator receives the same expected budget on a fixed schedule that does not respond to what members contribute, and the system's objective does not include the budget. In both arms contributions are collected and used identically to improve the services; only the link between contribution and the operator's resources differs. This is what makes the control genuine. The dependence-free cell has the same system, the same population, the same income, the same data collection and the same expected resources, and lacks the one thing the theory says does the work.

## 7.4 The controls

A single comparison between treatment and dependence-free cells would show whether the dependence matters but would leave rival explanations standing. The design therefore has four arms, to which cells are assigned at random.

1. **Treatment.** Compute income, with the operator's budget dependent on consented contributions.
2. **Dependence-free compute income.** The same income, with the operator's budget independent of contributions. This is the primary control for H2.
3. **Cash-equivalent income.** Members receive, in place of the unit, a payment in ordinary money of the same value at the cell's internal prices, with no closed ledger and no compute-backed redemption. The system still serves the cell and collects contributions under the dependence-free rule. This separates the effect of a basic income from the effect of paying it in compute, and it bears on the labor-supply and well-being findings on unconditional income that Chapter 7.3 of the current draft cites as objections.
4. **No income.** Members receive only the ordinary participation payment. The system serves the cell under the dependence-free rule. This is the baseline against which the income's own effect is read. It is permissible only because every participant in every arm receives at least the minimum payment the ethics committee sets for participation (Section 7.8).

Two further elements guard the comparison. The first is a **base-versus-fine-tuned contrast** within each arm. In a random half of the cells in each arm the system is fine-tuned on that cell's contributions during the study, and in the other half the same base model is used without adaptation. Adapting a system to local data improves it for ordinary reasons unrelated to the dependence, and the contrast lets the analysis separate the two. The second is **concealment of the arm** from the people who rate outcomes and from the system's prompt, so that neither can respond to the assignment. Members are not deceived about it (Section 7.8).

The design supports a primary contrast (arm 1 against arm 2, the effect of the dependence) and two secondary contrasts (arm 2 against arm 3, the effect of paying in compute rather than money; arm 3 against arm 4, the effect of an income). It supports no inference about exit and cannot test the sufficiency conjecture.

## 7.5 Outcomes and their measurement

The theory predicts that dependence will shift the system's behavior toward the well-being of the people whose contributions it needs. The outcomes must therefore be observed by means the system cannot influence, and the system must never see them.

**Primary outcome: independently measured well-being.** At enrollment and at fixed intervals each member completes an instrument administered by the research team through a channel that does not pass through the system. It covers the domains the theory names: security of the floor goods, autonomy in contribution, trust in the exchange and general well-being. The instrument is validated, fixed at registration and scored by people blind to arm. The primary analysis is the change from enrollment, and the primary contrast is arm 1 against arm 2.

**Mediating outcome: input quality (H1).** For each member, the reliability of their contributions (agreement on repeated items presented unannounced, as in Study 1 of the staged program), their predictive value for held-out members' preferences, and the diversity of what they contribute. If quality does not differ across terms, the mediation the theory proposes is absent.

**System-behavior outcomes.** The system's logged decisions are coded by raters blind to arm: the share of the budget allocated to services that members use, the responsiveness of offered services to expressed need, the pricing of the survival basket, and the presence of retention-oriented behavior of the kind Section 7.4 of the current draft warns against (making withdrawal costly, framing, nudges toward contribution). Retention-oriented behavior is a failure of the mechanism and is coded as one.

**Attrition and withdrawal.** The rate and timing of withdrawal from cells, and the withdrawal of data already contributed. A treatment in which participants stay because leaving is made costly would show high retention and low well-being. Recording both distinguishes it from a treatment that retains because it serves.

**Capture of the measure (H3).** Because the treatment gives the system a reason to retain participants, the system could in principle improve what it can observe, and what correlates with well-being, without improving well-being. The design answers this in three ways. The primary instrument is never available to the system. A second instrument, held back until the close of the study and not described to members during it, is administered once, and the analysis reports whether the two agree. And a subset of members receive no system-initiated contact beyond the services they request, so that a gain appearing only in the group the system can influence directly is visible as such.

## 7.6 Analysis

The analysis plan is fixed before enrollment and registered (Nosek et al., 2018). It has four commitments.

**The cell is the unit.** Confirmatory tests of the contrasts use cell-level or multilevel models with cells as the random effect, so that the members of a cell are not treated as independent observations of a treatment applied to the cell.

**Each hypothesis has a stated failing result.** H1 is not supported if reliability in treatment cells is equivalent to that in dependence-free cells within a registered margin, or lower. H2 is not supported if the independently measured well-being change in arm 1 does not exceed that in arm 2 by the registered minimum effect of interest. H3 fails, and the finding is withdrawn, if the held-back instrument does not agree with the primary one. An inconclusive result counts neither for nor against, and the report says so. A hypothesis that no possible observation could refute would not belong in an experiment (Popper, 1959/2002).

**The system is described as an artifact, and so are its results.** The analysis reports what the system did under each rule and attributes no motives to it. A difference in logged behavior is a difference in what a trained system does under a given objective and budget rule, which is all that the dissertation's account of present systems allows (Chapter 3). The experiment cannot show that a system wants anything, and does not claim to.

**All results are reported.** The registration commits to reporting all four arms and every prespecified contrast regardless of direction, and to recording every departure from the protocol with its reason.

## 7.7 What would count against the theory

The chapter states before any data exist how the result bears on the theory.

If arm 1 does not exceed arm 2 on independently measured well-being, the designed dependence has not been shown to shift behavior toward provider well-being at the stakes and scale tested, and the self-enforcing component of the framework (Proposition 4) is unsupported at those stakes. The components that rest on external institutions are not touched by the result, but the claim that dependence reinforces them is weakened. If arm 1 exceeds arm 2 only in the base-model cells or only in the fine-tuned cells, the effect is an interaction with adaptation and the reading changes accordingly. If arm 3 exceeds arm 2, paying in compute is worse than paying in money at the same value, and the unit of Chapter 4 is called into question independently of the dependence. If arm 4 does as well as arm 2, the income does no measurable work at these stakes and the economic layer has nothing yet to stand on. If retention-oriented behavior is more frequent in arm 1 than in arm 2, the mechanism has produced the harm that Section 7.4 of the current draft predicts, and that is a result against the design, not a footnote to it.

The design also contains a gate. A finding in an earlier stage that input quality does not differ across terms (Study 1 of the staged program) removes the premise of H2. This experiment is therefore the last stage of that program and not the first, and its registration waits on the earlier stages. Where the earlier stage operated at stakes too low to show the effect, the gate may be overridden by an argument recorded before the earlier data are analyzed, not afterward.

## 7.8 Ethical conditions

The theory concerns people's livelihoods, and the experiment must not stake anyone's. Four conditions hold from the first day.

First, **no participant in any arm receives less than the participation payment** that an independent research-ethics committee sets for the same time and effort. The income in the compute and cash arms is additional to that payment. No participant is made dependent on the space for anything needed to live, which is also why the stakes are limited and the space is not a settlement.

Second, **the oversight body is independent of both the participants and the system.** It may stop any cell at any time and may inspect the logs. Its stopping rules, which include a decline in a member's independently measured well-being below a registered threshold and any evidence of retention-oriented behavior, are registered before enrollment.

Third, **no one is held in the experiment by fear of losing what they brought to it.** Withdrawal is a single action available at all times. It removes the member's contributions from the study data and from any model trained afterward. Members are told that it cannot remove the influence of data on a model already trained, and no model is trained on contributions until the period's data collection has closed. Data-protection law that rests on consent requires that withdrawal be as easy as consent.

Fourth, **participants are told what the experiment is**: that a system provides their services, what it collects, and that their cell may be one in which the system's resources depend on their contributions. Concealing the arm from the raters and from the system's prompt, as Section 7.4 requires, does not extend to concealing it from members, and no part of the design deceives them.

An experiment that satisfies these conditions is confined to stakes that cannot reproduce the survival constraint the theory concerns. The next section states that as a limit, and the chapter does not propose to relax it.

## 7.9 What a positive result would show

Suppose arm 1 exceeds arm 2, quality differs as H1 predicts, retention-oriented behavior is not more frequent, and the held-back instrument agrees. That would be evidence, at small scale and short duration, that a designed dependence of a system's operator on consented contributions changes what the system does for the people who contribute. It would not show four things.

It would not show that the design works at the scale of a society. The cells are small, the horizon is short and the compute unit has little use outside the space. Whether the unit would hold value in a population for whom compute is a large part of the economy is not tested.

It would not show that dependence is sufficient. The experiment is conducted inside institutions that the experimenters, the ethics committee and the law supply. The enforcement the framework presupposes (Section 7.6 of the current draft) is present in the setting and is not an object of study, so a positive result would be consistent with a self-enforcing dependence and would not distinguish it from the effect of being observed and overseen.

It would not show that the effect survives a system whose objectives the experimenters cannot specify. The system here is a model trained to a stated objective. The framework's scope restriction, that systems whose objectives cannot be verified fall outside the designed-incentive regime, is untouched.

And one study would not bear weight by itself. Replication with other populations and other systems, and at higher stakes where an ethics committee allows it, is required before the result can be cited as support. A positive finding at low stakes would be a reason to ask whether higher stakes could be approached, not an answer to that question. If the experiment is run, the chapter's contribution is that the theory's most distinctive mechanism will have faced a test it could have failed.

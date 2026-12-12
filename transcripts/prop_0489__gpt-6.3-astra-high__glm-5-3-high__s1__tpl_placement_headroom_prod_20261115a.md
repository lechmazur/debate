# Debate prop_0489__gpt-6.3-astra-high__glm-5-3-high__s1__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0489
- proposition: Financial institutions should have to submit AI-driven credit-scoring models to independent third-party audits for racial and economic bias before deployment.
- model_pro: gpt-6.3-astra-high
- model_con: glm-5-3-high
- side_swap: True

## Turn 1: PRO Opening

- model: gpt-6.3-astra-high
- raw_words: 292
- clipped_words: 292
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] A lender can measure how often its loans go bad. It has a much harder time measuring how often it turns away people who would have paid. That blind spot is precisely why financial institutions should have to submit AI credit models to independent audits for racial and economic bias before deployment.
[P1.2] Consider a model that treats irregular paychecks as a warning sign. A nurse working variable shifts might earn enough every month to cover a car loan, yet score worse than a salaried worker with the same income and obligations. If variable schedules are concentrated among lower-income workers or particular racial groups, one modeling choice can systematically penalize them without ever using race.
[P1.3] An auditor could test the model on past borrowers whose repayment records are known, check whether it overstates default risk for particular groups, and compare it with a version that measures monthly cash flow instead. Where past lending decisions leave gaps, the auditor should flag what the data cannot establish. The standard isn’t equal approval rates. It’s whether lenders can assess repayment risk just as well without imposing an avoidable penalty.
[P1.4] Why require an outsider? The lender captures the savings from a faster launch. Rejected applicants bear much of the cost of a mistake, and none can see the pattern across thousands of applications. Even a conscientious internal team faces pressure to accept strong overall accuracy as sufficient.
[P1.5] An independent reviewer with access to the data and a duty to document findings can challenge that judgment.
[P1.6] Audits cost money and time. But testing a shared scoring rule before rollout is far more practical than asking borrowers to uncover its defects one denial at a time. A corrected score six months later won’t get that nurse to work tomorrow.

## Turn 2: CON Opening

- model: glm-5-3-high
- raw_words: 335
- clipped_words: 335
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6], [C1.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] Everyone in this room wants fair lending. The question is whether a mandatory, gate-keeping, third-party audit before deployment is the right tool, and it is not—because we already regulate this domain heavily, because the audits cannot deliver what they promise, and because the mandate itself creates harms that fall on the very people it claims to protect.
[C1.2] First, this is not an unregulated frontier. Fair-lending law already prohibits discrimination in credit, and federal regulators already examine lenders' models, data, and adverse-action reasons as part of routine supervision. Supervisors can demand changes, penalize violations, and do so continuously. The proposition adds a second, slower gate in front of a system that already has a guard.
[C1.3] If the existing regime is underfunded, the answer is resourcing it, not duplicating it with a private-sector checkpoint that answers to no electorate.
[C1.4] Second, the audit faces a measurement problem the PRO side quietly acknowledged. You cannot test a model's treatment of rejected applicants against repayment outcomes, because their outcomes never happened. Any pre-deployment "bias" verdict rests on assumptions the auditor must invent—and on a choice among competing fairness metrics that routinely conflict. Demographic parity, error-rate balance, and calibration point in different directions; whichever the auditor picks becomes an unaccountable policy decision dressed up as technical fact.
[C1.5] Third, the gate itself has victims. Every mandated delay before deployment is time the faster, broader model isn't expanding access. AI scoring is one of the few tools that reaches thin-file borrowers whom traditional underwriting locks out; a lapsed launch means they stay locked out. The mandate also raises fixed costs that large incumbents absorb and smaller challengers do not—concentrating lending in fewer hands, which is its own quiet bias.
[C1.6] And "independent" auditors are not independent in any deep sense. They are vendors, chosen and paid by the audited, with every incentive to become a rubber stamp once the audit is legally required. Mandate the stamp, and you get the stamp.
[C1.7] Better oversight, funded regulators, and post-deployment monitoring achieve the goal without the gate.

## Turn 3: PRO Rebuttal 1

- model: gpt-6.3-astra-high
- raw_words: 295
- clipped_words: 295
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P2.1] CON’s measurement objection cuts hardest against its own remedy. Wait until deployment, and what do we learn about applicants the new model rejects? We still don’t know whether they would have repaid. Worse, the lender may stop collecting precisely the evidence that could expose a mistake.
[P2.2] Run the proposed model on past borrowers the old system approved. Some would now be rejected. We know how they actually repaid. If the model consistently predicts substantially more defaults than occurred among lower-income borrowers in that sample, an auditor can document that error without inventing a single outcome.
[P2.3] Once the model takes over, comparable applicants may disappear from new repayment data altogether.
[P2.4] CON lists competing fairness metrics. But we needn’t settle every dispute about equal approval rates to check whether a lender systematically overstates risk. Public regulators can specify the tests, assign qualified auditors through a pooled fee system, and inspect their work. That breaks the link between pleasing a lender and winning its repeat business.
[P2.5] Routine supervision gives regulators power to intervene; it doesn’t guarantee independent scrutiny of each model before its first denial.
[P2.6] CON also counts every week of review as a week of lost lending. Auditors can begin work during final validation, and pooled fees can scale with lender size. Some launches will still face delays. But CON assumes that broader access overall tells us what happens to the borrowers most at risk of exclusion.
[P2.7] A model could approve more thin-file applicants overall while needlessly screening out Black borrowers with equally good repayment prospects. The lender gets to announce expanded access either way. The borrowers it turns away may never learn that a different scoring rule could have delivered those gains without shutting them out. That’s the comparison an independent auditor should make before launch.

## Turn 4: CON Rebuttal 1

- model: glm-5-3-high
- raw_words: 330
- clipped_words: 330
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5]
- cited_claim_ids: [P2.2], [P2.4], [P2.7]
- missing_claim_id_refs: (none)

[C2.1] The retrospective test [P2.2] sounds clever, but it collapses on contact with the people the proposition exists to protect. Run the new model on borrowers the old system approved, and you're testing on a population the old system already filtered. The thin-file, lower-income, disproportionately minority applicants that old underwriting excluded are simply absent from the sample. An auditor can measure how the new model treats people the old model liked—that's the easy case.
[C2.2] What she cannot measure is whether the new model would have served the excluded group fairly, because there are no ground-truth outcomes for them. And that's before the deeper problem: if the new model's whole value is reaching borrowers the old system rejected, the validation sample is least informative exactly where the model matters most.
[C2.3] Notice also what [P2.4] quietly concedes. Public regulators must specify the tests, qualify the auditors, inspect their work, and fund them through a pooled fee system. That is a description of a full regulatory apparatus—rulemaking, standards, fee schedules, oversight of the overseers. If regulators must build all that expertise anyway, the honest move is to empower those regulators directly, as I proposed.
[C2.4] Inserting a mandated private checkpoint between them and the lender adds cost and delay while answering to no electorate. And "regulators specify the tests" means regulators must pick among the competing fairness metrics I flagged—a policy choice with litigation attached, now embedded in a private contract rather than accountable public rulemaking.
[C2.5] On [P2.7]: yes, a model could expand access overall while screening out a subgroup. But under my remedy—resourced supervision, adverse-action scrutiny, post-deployment monitoring—that pattern becomes visible in actual outcomes, real approvals, real defaults, real complaints. Under PRO's remedy, the auditor issues a pre-launch opinion built on a censored sample, and everyone believes the problem was solved because a stamp says so. The stamp is the danger: it manufactures false confidence precisely where uncertainty is greatest, and it delays the expansion of access that real borrowers are waiting on today.

## Turn 5: PRO Pressure Questions

- model: gpt-6.3-astra-high
- raw_words: 61
- clipped_words: 61
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P3.1] Q1: If both models reject the same subgroup, how do your “real approvals, real defaults, real complaints” distinguish justified denials from systematic overestimation of that group’s risk?
[P3.2] Q2: For borrowers you call “the easy case,” would you require regulators themselves to check each model for racial and economic bias before launch, or let lenders start denying loans before anyone independent checks?

## Turn 6: CON Pressure Questions

- model: glm-5-3-high
- raw_words: 78
- clipped_words: 78
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C3.1] Q1: You said regulators will specify the tests, qualify auditors, inspect their work, and fund them via pooled fees. If regulators must build all that machinery anyway, why insert a private stamp between them and lenders instead of just empowering the regulator to clear models directly and accountably?
[C3.2] Q2: Your retrospective test only covers people the old system approved. What ground-truth evidence lets the auditor certify fairness for the excluded thin-file borrowers—without inventing outcomes you admit don't exist?

## Turn 7: PRO Rebuttal 2

- model: gpt-6.3-astra-high
- raw_words: 285
- clipped_words: 285
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P4.1] A1: Because setting a public standard takes fewer people than checking every model against it. A regulator can inspect a sample of auditors’ work and investigate disputed findings without staffing every review itself. Independent teams can conduct those reviews in parallel. The regulator retains enforcement authority; the auditor owes it a reproducible analysis, not a vote on whether the lender may launch.
[P4.2] A2: None where repayment outcomes are missing. No honest auditor could certify fairness for those borrowers. The motion requires an audit, not a certificate of fairness. An auditor can still run both models on historical applications, including rejected ones, and show whose approval decisions would change and where risk estimates remain unverified.
[P4.3] That distinction matters for CON’s strongest argument: delay hurts thin-file borrowers. Suppose the new model would admit many previously excluded applicants but barely any low-income applicants with irregular pay. We can see that pattern before launch. We cannot yet say whether it reflects repayment risk.
[P4.4] The auditor should flag that question for follow-up rather than hold up lending until impossible proof arrives.
[P4.5] Now suppose the same paycheck rule also disqualifies previously approved low-income workers whose actual repayment records show the model systematically overstates their risk. Here we have evidence to challenge the rule immediately. CON calls these borrowers “the easy case.” Why make them absorb preventable denials while we wait for better evidence about somebody else?
[P4.6] CON’s alternative either requires direct regulatory review before every launch, retaining the very checkpoint it objects to, or risks letting even demonstrable errors escape independent scrutiny until after deployment. A mandatory audit puts the evidence we already have to work before anyone loses credit and tells supervisors precisely where to look as new evidence emerges.

## Turn 8: CON Rebuttal 2

- model: glm-5-3-high
- raw_words: 314
- clipped_words: 314
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5]
- cited_claim_ids: [P4.2], [P4.4], [P4.5]
- missing_claim_id_refs: (none)

[C4.1] A1: Marginal approvals do the distinguishing. Any cutoff approves a band of borderline applicants, and how they actually repay tells you whether the line is set too strictly. If near-cutoff applicants from one group repay as well as another's, the denials just below the line were overestimation—visible in aggregate patterns, complaint volumes, and how lenders adjust over time. The signal isn't instant, but it's real evidence, whereas a pre-launch audit has zero signal about the excluded group, exactly as PRO conceded in A2 of this round.
[C4.2] A2: Neither of PRO's binaries. Supervisors already review models before and during use through model-risk supervision; my remedy is to resource that machinery, not bolt on a legally mandated private gate. If a regulator judges a novel model worth pre-clearing, that's an accountable public choice. What I reject is the proposition as written: a compulsory third-party stamp on every model, sold by vendors to the audited.
[C4.3] Watch what PRO's audit has become by this round [P4.2]-[P4.4]. It is no longer a certificate of fairness—it is an auditor who "flags questions for follow-up" because certification is impossible for the very borrowers the motion invokes. That is a supervision function, delivered slower and costlier, wearing a stamp that implies more certainty than it contains. The mandate buys delay plus manufactured confidence; regulators already get the flags.
[C4.4] And the "easy case" [P4.5]—qualified applicants wrongly denied—is precisely the error lenders have a profit motive to catch, since every false denial is revenue surrendered to a competitor. No comparable discipline disciplines the auditor, who wins repeat business by passing models.
[C4.5] The decisive comparison: my alternative extracts truth from real repayment outcomes and locates pre-launch judgment with supervisors who answer to the public. PRO's extracts an opinion from a censored sample, stamps it, and bills the thin-file borrowers waiting outside the gate for the privilege. That trade fails the people it claims to protect.

## Turn 9: PRO Closing

- model: gpt-6.3-astra-high
- raw_words: 193
- clipped_words: 193
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5], [P5.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P5.1] CON asks us to trust “real repayment outcomes.” So do I. The decisive question is whose repayment we get to see.
[P5.2] CON says that if two groups repay equally well just above the cutoff, the lender must have overstated risk for one group just below it. That conclusion doesn’t follow. Both groups could be scored accurately on both sides of the line. Or a penalty for irregular pay could push reliable borrowers well below it.
[P5.3] Studying the people who squeaked through cannot tell those stories apart.
[P5.4] Before deployment, an independent auditor can examine borrowers the old system approved whom the new model would reject. Their repayment records are real. If the new rule systematically overstates risk for Black or low-income borrowers in that sample, the auditor can document it before the first denial. Once the rule takes effect, the lender stops getting fresh repayment evidence from precisely those borrowers.
[P5.5] A profit motive cannot supply missing data.
[P5.6] CON would leave that independent check optional. An audit takes time, but it needn’t wait for every uncertainty to disappear. Require lenders to confront the evidence before their own scoring rules make the mistake harder to detect.

## Turn 10: CON Closing

- model: glm-5-3-high
- raw_words: 197
- clipped_words: 197
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4], [C5.5], [C5.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C5.1] The one question that decides this debate: what does the stamp actually certify?
[C5.2] By PRO's own admission, it cannot certify fairness for the thin-file, historically excluded borrowers the motion invokes. Their outcomes don't exist, and no auditor can invent them. So the mandate's central promise fails precisely for the people it names.
[C5.3] What remains is the "easy case": approved borrowers a new model would reject. But lenders profit from catching false denials—every one is revenue surrendered to a competitor—while auditors profit by passing models. Discipline exists on my side of the ledger; none disciplines the stamp.
[C5.4] And the retrospective test studies only the population the old, exclusionary system liked. The new model's entire value is reaching people that system turned away. The audit is least informative exactly where it matters most.
[C5.5] So we're left with a mandatory gate that: certifies what it can't establish, samples where it can't learn, bills the borrowers waiting outside, and concentrates lending among incumbents who can absorb the cost. Meanwhile, real repayment outcomes, complaint patterns, and resourced public supervision expose actual bias with actual evidence.
[C5.6] Reject the stamp. Keep the guard, fund the guard, and let real outcomes—not manufactured confidence—do the truth-telling.

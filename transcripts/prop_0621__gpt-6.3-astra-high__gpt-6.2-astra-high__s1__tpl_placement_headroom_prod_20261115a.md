# Debate prop_0621__gpt-6.3-astra-high__gpt-6.2-astra-high__s1__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0621
- proposition: Prosecutors should be required to disclose the source code, training data summaries, and error rates of any algorithmic risk tool used in charging, bail, or sentencing.
- model_pro: gpt-6.3-astra-high
- model_con: gpt-6.2-astra-high
- side_swap: True

## Turn 1: PRO Opening

- model: gpt-6.3-astra-high
- raw_words: 291
- clipped_words: 291
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6], [P1.7], [P1.8]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] If the state wants a risk score to count against you, it owes you a meaningful chance to show why that score is wrong. That obligation starts when the score influences a decision, not when a prosecutor chooses to mention it in court.
[P1.2] Imagine a woman facing detention because a tool flags her as likely to miss court. She has never missed a hearing. Her county recently changed records systems, and her attendance history appears as a blank. The prosecutor reads out the inputs.
[P1.3] She agrees the field is blank. What she cannot see is that the software treats missing records as missed appearances.
[P1.4] That is why prosecutors must disclose the source code for the version used. A defense expert can trace how that blank became a penalty. A training data summary answers a different question: did the tool learn from records that counted even court-approved absences as failures to appear? And error rates tell the judge how often people flagged as high risk who were released actually showed up.
[P1.5] None of these disclosures substitutes for the others.
[P1.6] Requiring evidence of a defect before ordering disclosure gets the burden backward. The defense needs the material to discover the defect. And a rule limited to scores formally introduced in court would miss the score that tipped a prosecutor toward a more serious charge, changing the defendant’s bargaining position before any hearing.
[P1.7] Disclosure to the defense need not mean publication. Protective orders can safeguard proprietary code, and summaries need not identify anyone in the training set. The state can secure access when it buys the tool. If a vendor refuses, the state should forgo that tool.
[P1.8] Its contract with a supplier should never decide what a person can challenge before losing their liberty.

## Turn 2: CON Opening

- model: gpt-6.2-astra-high
- raw_words: 290
- clipped_words: 290
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] The state should have to explain how a score affected a person’s liberty, including when it influenced a charge behind closed doors. But making three disclosures compulsory for every tool confuses a right to test an inference with a right to obtain the same materials in every case.
[C1.2] Take the blank attendance record. Suppose the county’s records interface converts a blank to a missed appearance before the scoring program ever sees it. An expert could read every line of that program and find nothing wrong. What counsel needs before the bail hearing is a trace from the original record through each transformation to the score, and a recalculation using the correct history.
[C1.3] Conversely, if a published points table explicitly penalizes blanks, counsel can demonstrate the penalty by hand. Making use of that table contingent on obtaining the software supplier’s code buys little; abandoning it could leave the same judgment to an undocumented prosecutorial hunch.
[C1.4] Error rates pose a different problem. A county that detains most people flagged as high risk cannot observe whether they would have appeared if released. A rate calculated among the few released describes a selected group. The honest answer may be that no reliable local estimate exists.
[C1.5] The judge needs to know what that uncertainty does to the state’s argument, not merely how often predictions failed somewhere else.
[C1.6] Require notice, the scoring trace, and evidence of fitness for the particular use. Let counsel obtain code or training information when needed to investigate a plausible source of error, without having to prove a defect first. Bar reliance when meaningful testing is impossible. That standard reaches beyond the prescribed disclosures when they are inadequate and avoids demanding them when the defense can already reproduce and challenge the result.

## Turn 3: PRO Rebuttal 1

- model: gpt-6.3-astra-high
- raw_words: 290
- clipped_words: 290
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P2.1] CON’s test breaks down precisely when the scoring trace looks impeccable.
[P2.2] Suppose the defendant really did miss a hearing. The published table assigns two points, the software adds two, and counsel verifies the arithmetic by hand. But suppose the tool learned to predict missed hearings from records that counted court cancellations as no-shows. Nothing in this defendant’s file suggests that problem.
[P2.3] A training summary explaining how the outcome was defined could expose it. Under CON’s rule, what makes that suspicion “plausible” enough to get the summary before bail is decided?
[P2.4] CON’s interface example establishes that a trace can be necessary alongside disclosure. It hardly establishes that access to code should be conditional. A trace shows which value entered the scoring program in this case. The code lets an expert check whether the program distinguishes a confirmed absence from a missing record when it receives either.
[P2.5] And if a supplier simply implemented a published table, why should securing that implementation once per version force a return to prosecutorial hunches?
[P2.6] CON is right that detained defendants cannot tell us what would have happened on release. That is precisely why prosecutors must disclose measured error rates with their denominators and limits. If the only rate comes from a small, selected group of released defendants, counsel can show the judge exactly how narrow the evidence is. If no error rates exist at all, the state has no business using that tool to justify detention.
[P2.7] CON would spend scarce time before a hearing litigating which materials the defense deserves. Prosecutors can secure all three in advance and disclose them routinely. Defense counsel can then spend that time deciding which challenges matter, without first having to persuade a judge that an unseen flaw is worth investigating.

## Turn 4: CON Rebuttal 1

- model: gpt-6.2-astra-high
- raw_words: 290
- clipped_words: 290
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C2.1] “What counted as a missed hearing?” is a question the prosecutor must answer before asking a judge to draw any inference from those two points. Counsel need not find a mislabeled cancellation in this woman’s file. The state must document the outcome definition and show that the score predicts genuine absences. If checking that definition requires the training summary, produce it.
[C2.2] If the state cannot substantiate its answer before the hearing, the score gets no weight. That puts the burden where it belongs without pretending that a dispute about labels also calls for source code.
[C2.3] Take the published table. Run the version used on the woman’s record with a blank, a confirmed absence, and a confirmed appearance, changing nothing else. Counsel can show the judge whether the blank drew an unauthorized penalty and what correcting it does to the recommendation. If the result cannot be reproduced or the scoring rule is hidden, order inspection.
[C2.4] Securing code once per version reduces duplication; it does not explain why a court should disregard a calculation counsel has independently verified if the supplier withholds its implementation.
[C2.5] Disclose measured error rates with their limits. If outcomes among a handful of released defendants cannot support detention, exclude that inference. But “no business using that tool to justify detention” is narrower than the motion. Suppose prosecutors use the published table only to reconsider detention requests and recommend release in cases they would otherwise oppose.
[C2.6] Barring that use because the supplier withholds code takes away a route to release without making a single adverse score easier to contest. The right test is whether counsel can challenge what the state claims about this person, not whether the prosecutor can deliver three specified items regardless of what remains in doubt.

## Turn 5: PRO Pressure Questions

- model: gpt-6.3-astra-high
- raw_words: 59
- clipped_words: 59
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P3.1] Q1: If a falsely high score costs a defendant the second look that could have secured her release, how can you say your screening tool produces no adverse scores?
[P3.2] Q2: If defense counsel can apply your published table by hand, why can’t prosecutors do the same or implement it in code they can disclose, preserving that route to release?

## Turn 6: CON Pressure Questions

- model: gpt-6.2-astra-high
- raw_words: 64
- clipped_words: 64
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C3.1] Q1: If counsel and the prosecutor independently reproduce the score by hand, what challenge to that calculation becomes possible only when the prosecutor writes disclosable code to do the same arithmetic?
[C3.2] Q2: If no error rate exists for a release screen, must the prosecutor disregard a favorable score even when the defendant understands that limitation and asks that the score count in her favor?

## Turn 7: PRO Rebuttal 2

- model: gpt-6.3-astra-high
- raw_words: 291
- clipped_words: 291
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6], [P4.7], [P4.8]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P4.1] A1: None. When both sides use a published table by hand, there is no software code to disclose and no obligation to write any. When software screens the docket, prosecutors must disclose the code that ran. Writing new code afterward would tell us nothing about what happened.
[P4.2] A2: Yes. Even if she asks the prosecutor to count it, a score with no measured error rate should carry no official weight. The prosecutor can still recommend release based on the facts that earned her that score.
[P4.3] CON focuses on the woman who knows the screen helped her. Consider the woman whose name never made the reconsideration list.
[P4.4] Suppose the published rule grants a second look to everyone scoring two points or fewer. The software correctly calculates two points but selects only scores *below* two. Both lawyers reproduce her score perfectly. Even CON’s proposed tests with three different attendance records could confirm every point assignment.
[P4.5] The mistake lies in the instruction that turns a score into a second look.
[P4.6] An expert inspecting the code can spot that cutoff and identify an entire class of defendants who deserve reconsideration. Could someone also catch it by comparing scores against the full selection list? Certainly. Why make defense access depend on persuading a judge that other ways of finding the mistake will fail?
[P4.7] The same problem defeats CON’s appeal to consent. One beneficiary can accept uncertainty for herself. She cannot accept it for everyone the screen passes over. Without measured error rates, how often does the screen miss people who would reliably appear?
[P4.8] Prosecutors can preserve second looks by reviewing the underlying facts directly while they evaluate the screen. Nobody should have to qualify for that review through a process the state cannot open to inspection.

## Turn 8: CON Rebuttal 2

- model: gpt-6.2-astra-high
- raw_words: 291
- clipped_words: 291
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C4.1] A1: I can’t say that. A falsely high score can cost someone a second look. Notice must reach the woman left off the list, and the trace must end with the selection decision, not the points total. She must be able to seek reconsideration on the facts without first earning it through the screen.
[C4.2] A2: They can do either. But checking one disputed score by hand is not screening a docket by hand. Writing new software takes work, and the new program still has to be checked against the rule. What justifies requiring replacement if counsel can already test the decisions the existing program made?
[C4.3] Take the cutoff. Apply the published rule to the recorded scores and compare the resulting list with the people actually referred. That check identifies every two-point defendant wrongly omitted, whether the trouble was a faulty instruction or a clerk using the wrong list. Require that comparison as part of documenting how the screen was used; don’t leave each defendant to guess at the bug.
[C4.4] If the state cannot account for the selections, open the implementation to inspection or stop relying on it.
[C4.5] A cutoff check cannot establish predictive accuracy. But PRO would give a favorable score no weight even as a reason to review the facts. One woman’s consent cannot bind everyone else; that’s why a high score cannot justify denying a request for reconsideration. It doesn’t follow that a low score must never trigger one.
[C4.6] Saying prosecutors can still review the underlying facts misses the point: the referral brings those facts to their attention. Require evidence of predictive accuracy before the state asks a judge to rely on a prediction. Don’t demand it as the price of putting someone’s file back on the prosecutor’s desk.

## Turn 9: PRO Closing

- model: gpt-6.3-astra-high
- raw_words: 187
- clipped_words: 187
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P5.1] CON says, “the referral brings those facts to their attention.” Exactly. The prosecutor has already relied on a prediction the moment it decides whose file comes back to the desk.
[P5.2] One woman gets reconsideration automatically. Another gets notice that she can ask for it. If those opportunities were equivalent, losing the automatic referral wouldn’t matter. CON’s strongest argument for keeping the screen depends on that difference.
[P5.3] Now suppose the county performs CON’s entire cutoff check. Every name matches. That proves everyone with a qualifying score got a second look. It tells us nothing about whether the score predicts genuine absences or how often it overlooks people who would appear.
[P5.4] Yet CON would let that prediction allocate prosecutorial attention without a single measured error rate.
[P5.5] The defense deserves to examine that decision from what the tool learned, through what the software actually did, to how often its predictions failed. Prosecutors can secure the training data summary, source code, and error rates before screening a single file. The woman they passed over shouldn’t have to persuade a judge to open the process that already cost her a second look.

## Turn 10: CON Closing

- model: gpt-6.2-astra-high
- raw_words: 194
- clipped_words: 194
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C5.1] The woman passed over loses something real: an invitation to reconsideration is worth more than permission to ask. That is why the prosecutor must account for omissions. It does not make all three disclosures indispensable.
[C5.2] Give the concern about accuracy its full force. Suppose the prosecutor discloses the training summary and measured error rates, and they support using the published table for referrals. Counsel can apply that table to the docket and compare the names it calls for with the files that reached the prosecutor’s desk. That comparison catches every wrongly omitted two-point defendant, even if the code was correct and someone sent the wrong list.
[C5.3] What does the omitted woman gain by forbidding referrals solely because the supplier withholds its code? She gets no automatic review under that rule either. Now neither does the woman whose file would have come forward.
[C5.4] The state must make its selections testable before relying on them; no defendant should have to guess at a bug. If that requires opening the code, open it or stop using the screen. But where counsel can already test both the rule’s justification and its execution, withholding a second look protects nobody.

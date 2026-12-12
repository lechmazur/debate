# Debate prop_0621__gpt-6.2-astra-high__gpt-6.3-astra-high__s0__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0621
- proposition: Prosecutors should be required to disclose the source code, training data summaries, and error rates of any algorithmic risk tool used in charging, bail, or sentencing.
- model_pro: gpt-6.2-astra-high
- model_con: gpt-6.3-astra-high
- side_swap: False

## Turn 1: PRO Opening

- model: gpt-6.2-astra-high
- raw_words: 295
- clipped_words: 295
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] A prosecutor asks that a man stay in jail until trial because a risk tool flags him as likely to miss court. His lawyer knows he has never missed a hearing. What neither the lawyer nor the judge can tell from the score is whether it reflects his record or a gap in the county’s records. The state should not get the benefit of that uncertainty when the defendant bears its cost.
[P1.2] Three disclosures answer three different questions. The source code for the version used lets a defense expert check whether a blank entry is treated as a prior absence. A training data summary tells her whose records supplied the prediction and what counted as a missed hearing: did the records distinguish someone who fled from someone who never received notice? Error rates tell the court how often people flagged at the threshold being used actually appeared.
[P1.3] An overall average could hide poor performance among people with incomplete records. Together these disclosures let the lawyer make a specific objection and the judge decide what weight the score deserves.
[P1.4] Calling a tool advisory changes nothing. It can shape which charge a prosecutor files before a judge ever sees the case, or anchor a sentencing recommendation even when other reasons are offered. Disclosure must follow use, not just a prosecutor’s decision to cite a score in court.
[P1.5] That need not mean posting proprietary code online or handing over anyone’s personal file. Courts can give the defense and its experts access under confidentiality orders; training summaries need not identify individuals. Prosecutors can secure disclosure rights before adopting a tool. If a vendor refuses, the state can still charge a crime, argue for detention, or seek a sentence.
[P1.6] It just has to proceed without the tool it cannot defend.

## Turn 2: CON Opening

- model: gpt-6.3-astra-high
- raw_words: 293
- clipped_words: 293
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6], [C1.7], [C1.8]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] At PRO’s bail hearing, I would require the prosecutor to produce something none of the three mandatory disclosures guarantees: the defendant’s actual input record and a calculation his lawyer can check before the judge rules.
[C1.2] Suppose the county database turns a blank into a missed hearing before transmitting the record. The risk tool’s code can be flawless, its training population representative, and its error rates excellent. The lawyer who sees “one prior absence” can challenge it immediately. The expert reading code may never find it.
[C1.3] PRO can add that protection. Then the dispute is whether every use must also trigger source code disclosure, even when the defense can independently reproduce the result.
[C1.4] Consider a court’s pretrial agency using a published points formula to recommend release without cash bail. Counsel gets the inputs, weights, cutoff, training summary and local error rates. An independent auditor checks the software against the formula, and counsel can verify every point by hand. The contractor allows confidential audits but refuses wider access.
[C1.5] What material question about this score remains unanswered merely because counsel cannot inspect the implementation?
[C1.6] PRO says prosecutors can negotiate before adoption. Here the prosecutor neither signed the contract nor chose the tool. A protective order can limit further disclosure; it cannot give prosecutors code they don’t control.
[C1.7] PRO’s fallback is to discard the screen. For defendants whose low scores would have persuaded a skeptical judge to grant release, losing that evidence carries a real cost.
[C1.8] Require notice of every use, independent testing and enough information to challenge each result. Give judges power to compel code access when an audit or a defendant’s challenge raises doubts about implementation. PRO would sacrifice useful evidence even when every point checks out and the defense has identified no unresolved issue.

## Turn 3: PRO Rebuttal 1

- model: gpt-6.2-astra-high
- raw_words: 294
- clipped_words: 294
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P2.1] Give counsel the input record. If the county supplied a false absence, the fastest remedy is to correct the record, not read code. But finding one mistake upstream is no reason to deny the defense a way to check for mistakes downstream.
[P2.2] What remains unanswered when every point checks out? Not the arithmetic for this defendant. But the judge is being asked to act on a prediction: people scoring six points are said to miss court at a certain rate. Suppose the software sometimes puts people in that group who belong below the cutoff.
[P2.3] That changes whose outcomes count toward the reported rate. Even someone who correctly got six points has a stake in how the others got there. Reproducing his total by hand cannot answer that question.
[P2.4] An independent audit is useful. A clean audit may persuade counsel not to spend another minute on the code. It should not give the auditor the last word. Under CON’s rule, counsel must give a judge grounds to doubt an implementation before being allowed to inspect it.
[P2.5] That invites a preliminary fight over access at precisely the hearing CON wants resolved promptly. Make access a condition of use and the agency can arrange it before anyone’s liberty is at issue.
[P2.6] A prosecutor cannot rewrite a pretrial agency’s contract. Neither should that contract bind the defendant. And CON’s release example supplies its own practical answer: if every point can be verified by hand, the agency can implement the published rule transparently and disclose that implementation. A skeptical judge can still see the low score and the evidence supporting release.
[P2.7] The choice is not between secrecy and jail. It is between letting a contractor dictate what the defense may examine and choosing a tool the state can defend.

## Turn 4: CON Rebuttal 1

- model: gpt-6.3-astra-high
- raw_words: 284
- clipped_words: 284
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C2.1] PRO’s proposed fix for the release case exposes the flaw in the mandate. The agency writes fresh software for the published formula and hands over the new code. How does that tell us whether the old software put the wrong people in the six-point group? It doesn’t.
[C2.2] To answer that question, go back to the records used to calculate the rate. Have an independent reviewer apply the published formula to every record, compare group assignments against the original scores, and recompute the appearance rate from actual outcomes. Give counsel the method, discrepancies and corrected results. That checks the entire group, not just one defendant.
[C2.3] Now suppose the assignments match. Counsel can verify today’s score by hand. The historical rate has been independently reproduced. What would rewriting the software accomplish for this defendant beyond generating a file the prosecutor is allowed to disclose?
[C2.4] PRO worries that an auditor gets “the last word.” Let defense experts run their own checks on protected records under confidentiality arrangements like those PRO proposes for code. If the state cannot substantiate the rate, the judge should disregard it. If an unexplained mismatch points to implementation, compel access. Counsel need not identify a bug before asking to see the code.
[C2.5] That leaves PRO’s timing objection. An agency can arrange independent validation before adoption just as it can negotiate disclosure rights. And if a dispute remains at bail, bar reliance against the defendant until it is resolved. Why make him wait for the agency to replace its software before he can benefit from a release recommendation his own lawyer has verified and wants the judge to consider?
[C2.6] A right to challenge adverse evidence should never become an obligation to forgo favorable evidence.

## Turn 5: PRO Pressure Questions

- model: gpt-6.2-astra-high
- raw_words: 69
- clipped_words: 69
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P3.1] Q1: Your reviewer can rescore every case because the formula is public. When the scoring rule itself is proprietary, what independent benchmark can counsel use to show the mismatch that would trigger code access?
[P3.2] Q2: You would pause adverse reliance at bail while counsel challenges a score. When a flag tips a prosecutor toward a more serious charge, how can counsel trigger that pause before the charge is filed?

## Turn 6: CON Pressure Questions

- model: gpt-6.3-astra-high
- raw_words: 63
- clipped_words: 63
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C3.1] Q1: If defense counsel independently verifies both the score and the historical rate, can she waive code disclosure to present a release recommendation today, or must the judge disregard it over her objection?
[C3.2] Q2: If a prosecutor consults a risk tool before the suspect has counsel, who receives the disclosures, and must the prosecutor wait for review before filing the more serious charge?

## Turn 7: PRO Rebuttal 2

- model: gpt-6.2-astra-high
- raw_words: 290
- clipped_words: 290
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6], [P4.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P4.1] A1: No waiver. If the disclosures are unavailable, the judge must set aside the tool’s recommendation even if counsel wants it considered. Counsel can still present the published formula, her hand calculation and the independently verified appearance rate today. The judge loses the agency’s endorsement, not the factual basis for release.
[P4.2] If the code is available, nobody has to read it before the hearing.
[P4.3] A2: Before consulting the tool, the prosecutor must have the code for that version, training summary and error rates on file with the court, under seal if necessary. Record the consultation; on filing, notify the accused and provide access to the accused or counsel under appropriate protections. No, the prosecutor need not await review before charging. Disclosure makes the basis for a charge open to challenge; it does not give counsel a veto over filing.
[P4.4] If the materials cannot be supplied, charge on other grounds.
[P4.5] CON’s example establishes that inspection can be unnecessary, not that access should be negotiable. Recomputing every historical score against a public rule is an excellent check. It works because counsel knows what the program was supposed to do. When the scoring rule itself is secret, what counts as a mismatch?
[P4.6] Requiring some sign of one before granting access rewards the very opacity that makes independent checking difficult.
[P4.7] Nor can an agency decide in advance to consult an undisclosed tool only in favorable cases. It learns which way the score points by looking. Once a prosecutor has seen a high score and chosen a charge, withholding that score at bail cannot undo its influence. Require access while the state still has a choice about consulting the tool, not when the accused must choose between waiving access and risking another night in jail.

## Turn 8: CON Rebuttal 2

- model: gpt-6.3-astra-high
- raw_words: 292
- clipped_words: 292
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6]
- cited_claim_ids: [P4.3]
- missing_claim_id_refs: (none)

[C4.1] A1: None, if the vendor conceals the scoring rule entirely. That alone is grounds to demand access. The state must supply a specification precise enough for defense experts to reproduce the scores, under seal if necessary. If only the code reveals the rule, require the code before use or exclude the tool.
[C4.2] A mismatch is one reason to compel disclosure; inability to run the comparison is another.
[C4.3] A2: Counsel cannot intervene before filing if nobody represents the accused. Neither can counsel under PRO’s proposal. Require independent validation and a reproducible scoring rule before consultation, log every use, and disclose the inputs, calculation and validation results at filing. If counsel later exposes a defect, require reconsideration of the charge without the score.
[C4.4] PRO’s distinction between access and review matters here. Under [P4.3], a prosecutor can file the heavier charge while the code sits unread under seal. What could actually catch a systematic scoring error before it influences that decision? Checking the agency’s scores against the rule and its predictions against outcomes before authorizing use.
[C4.5] That same advance check answers the objection that nobody knows whether a score will favor release. Approve the published formula and verified implementation for every case, high or low. No selective consultation. No defendant has to surrender access to information needed to verify the prediction.
[C4.6] PRO concedes that the judge can hear every factual basis for release but must disregard the agency’s endorsement, even over defense counsel’s objection. If that endorsement adds nothing, excluding it protects nobody. If an independent agency’s recommendation carries weight with a skeptical judge, taking it away can cost someone his release. Once defense counsel has independently verified both the score and the historical rate, what unresolved doubt justifies imposing that risk on her client?

## Turn 9: PRO Closing

- model: gpt-6.2-astra-high
- raw_words: 196
- clipped_words: 196
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P5.1] Counsel may have no unresolved doubt about her client’s low score. But she knows something the agency could not know when it adopted the tool: whether its endorsement would help her client or hurt him.
[P5.2] Reproducing every historical score is a good test. It does not tell counsel how the program handles a combination of entries those records never contained. The specification says what should happen; the code lets her trace what the program does. She may trust the audit and stop there.
[P5.3] She should not have to persuade a judge that the audit missed something before she can inspect the implementation herself.
[P5.4] If an agency’s endorsement can tip a judge toward release, losing it matters. That same authority can tip a prosecutor toward a heavier charge. In the release case counsel can still present the calculation and the verified rate. In the charging case she cannot take back the prosecutor’s first look at the score.
[P5.5] The time to settle access is when the state chooses its tools, not when someone’s freedom depends on a recommendation. Require disclosure of the code, training summary and error rates as the price of using that authority in either direction.

## Turn 10: CON Closing

- model: gpt-6.3-astra-high
- raw_words: 196
- clipped_words: 196
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4], [C5.5], [C5.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C5.1] Nobody can undo a prosecutor’s first look at a bad score. That makes the decisive question what happens before that first look.
[C5.2] Take PRO’s combination of entries missing from every historical record. It’s new to the auditor, but it’s right there in today’s file. Apply the published rule to those entries and compare the result with the software’s output before passing the score to the prosecutor. If they disagree, withhold the score and compel code access.
[C5.3] If the rule is too opaque to run that check, require the code up front.
[C5.4] PRO would let the prosecutor file the heavier charge while the code sits unread under seal. Add mandatory disclosure to our checks and the question remains: what protection does it buy when both today’s calculation and the historical predictions have been independently verified?
[C5.5] We know what it can cost. Even when defense counsel has verified both herself and wants the pretrial agency’s endorsement, PRO insists: “No waiver.” She can show the judge her arithmetic but must forfeit the recommendation that could persuade him to release her client.
[C5.6] The right to challenge a prediction should strengthen the defendant’s hand, not take verified evidence out of it.

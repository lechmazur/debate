# Debate prop_0633__claude-opus-5-6-high__gpt-6.3-astra-high__s0__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0633
- proposition: Governments should require large employers to treat algorithmic hiring and promotion tools as “high-risk,” including mandatory bias testing and audit trails.
- model_pro: claude-opus-5-6-high
- model_con: gpt-6.3-astra-high
- side_swap: False

## Turn 1: PRO Opening

- model: claude-opus-5-6-high
- raw_words: 328
- clipped_words: 328
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6], [P1.7], [P1.8], [P1.9]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] A rejected applicant can see the rejection. She cannot see that a ranking model pushed her down because of a career gap, a zip code, or a women's college on her résumé. Neither, very often, can the employer. That is the problem this policy solves: discrimination that is already illegal but practically undetectable.
[P1.2] The risk is real. Amazon reportedly abandoned an experimental résumé screener after finding that it penalized résumés containing the word "women's." It had learned from past hiring, and past hiring was skewed. Amazon caught it because Amazon looked.
[P1.3] The motion's demand is simple: every large employer must look.
[P1.4] Why call these tools high-risk? Because of what they decide and how widely. Jobs and promotions determine income, often health coverage, and the course of a career. A biased manager harms the people in front of him; a biased model applies the same error to every applicant, across every branch, at once.
[P1.5] And when many employers buy from the same vendor, one flaw can follow a person from application to application.
[P1.6] Existing law cannot do this work alone. Anti-discrimination statutes largely rely on victims to complain, yet applicants rarely know an algorithm screened them, let alone how others fared. Bias testing finds disparities before thousands are filtered out. Audit trails preserve what the tool recommended, which version ran, and who acted on it, so a wrongful decision can be proved and a fair one defended.
[P1.7] Without records, rights become guesses.
[P1.8] The burden is proportionate. The duty falls on large employers, which have the applicant volume to make testing meaningful, the compliance staff to run it, and the bargaining power to demand answers from vendors. No tool is banned. Good tools gain credible proof that they work.
[P1.9] So the question for CON is this: if an employer lets software decide who gets a livelihood, why should it be allowed not to know whether that software discriminates? Voluntary checking rewards those who never ask. Governments should make asking mandatory.

## Turn 2: CON Opening

- model: gpt-6.3-astra-high
- raw_words: 291
- clipped_words: 291
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6], [C1.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] Consider two ways a national retailer promotes store managers. In one, software scores a standardized work sample against a published rubric. In the other, regional directors privately decide who has “leadership presence.” Under this motion, the first method triggers mandatory bias testing and audit trails. Switching to the second makes those extra duties disappear.
[C1.2] Why give employers a regulatory discount for making decisions harder to inspect?
[C1.3] That incentive matters even for large employers. A retailer considering structured assessments for dozens of specialist roles must justify the cost of testing and documenting each new use. Leaving those decisions to managers requires no new compliance budget. Nobody has to intend to discriminate for the rule to favor the less accountable process.
[C1.4] And company size tells you little about whether a test will reveal discrimination. A national chain might promote only a handful of pharmacists to regional leadership each year. Split that pool by demographic group and one decision can swing the apparent disparity. Pool pharmacists with warehouse supervisors to get bigger numbers and opposite disparities can cancel out.
[C1.5] A version log can tell you which formula ran. It cannot fix that comparison.
[C1.6] PRO’s résumé screener illustrates where compulsory scrutiny makes sense: an opaque model learning from past decisions and filtering applicants at scale. Require targeted testing and technical logs there. For large employers generally, require records of selection criteria and outcomes across both human and automated decisions, with deeper investigation where disparities emerge or a process poses particular risks.
[C1.7] PRO asks why employers should be free to ignore discrimination. They shouldn’t. But when the easiest way to escape a high-risk designation is to replace a published scoring rule with a director’s private judgment, the government has drawn the line in the wrong place.

## Turn 3: PRO Rebuttal 1

- model: claude-opus-5-6-high
- raw_words: 312
- clipped_words: 312
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7], [P2.8], [P2.9]
- cited_claim_ids: [C1.6], [C1.1], [C1.3]
- missing_claim_id_refs: (none)

[P2.1] CON has already conceded the core of this motion. [C1.6] accepts that compulsory scrutiny "makes sense" for opaque models filtering applicants at scale. What remains is whether employers can escape it by claiming their tool is the harmless kind.
[P2.2] That is the flaw in CON's targeted alternative. Someone must decide which tools are opaque or risky before anyone has tested them. Amazon's screener didn't arrive labeled "biased." A published rubric can also hide a problem: the criteria may be visible while the software's scoring of each work sample is not.
[P2.3] Mandatory testing is how we tell a safe tool from one that merely looks safe.
[P2.4] Now take the store managers in [C1.1]. If the rubric really is simple and transparent, documenting and testing it should be relatively easy. The heaviest work falls on complex systems, exactly where it belongs. And the director judging "leadership presence" gets no legal immunity: discrimination law still applies to him.
[P2.5] Nor does this motion stop governments from demanding better records of human decisions too.
[P2.6] Would employers really abandon software to avoid an audit? They buy these tools because managers cannot consistently read enormous applicant pools. Compliance costs must be weighed against losing that speed and scale, a trade [C1.3] never makes.
[P2.7] CON's own remedy also undercuts its cost objection. It would require large employers to record criteria and outcomes across every human and automated decision. That is a compliance budget too, and potentially a broader one.
[P2.8] Finally, the pharmacists. Small groups make one statistical method noisy; they don't make testing pointless. Employers can combine comparable promotion rounds over time, or change a résumé's gender signals and see whether the score moves. Where numbers are thin, the audit trail matters more, because it shows what happened to the individual.
[P2.9] CON would investigate "where disparities emerge." But disparities don't announce themselves. They emerge when someone is required to look.

## Turn 4: CON Rebuttal 1

- model: gpt-6.3-astra-high
- raw_words: 297
- clipped_words: 297
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6], [C2.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C2.1] PRO asks how regulators can spot a biased model before testing it. They don’t have to. They can ask whether the system learns from past hiring decisions, whether its scores can be independently reproduced from disclosed rules, and how many people it can screen out. Those are facts about design and use, not a vendor’s assurances of fairness.
[C2.2] If the rubric is public but the scoring is hidden, that system fails the reproducibility check. Amazon’s screener would have triggered scrutiny before anyone knew which words it penalized.
[C2.3] Now take the case PRO still needs to win. A promotion panel grades work samples by hand. A spreadsheet applies published weights and ranks the candidates. The panel could do the arithmetic itself.
[C2.4] Where exactly is the enormous loss of speed and scale if a department with twelve candidates keeps doing that manually? PRO defends the mandate with the very mass screening cases both sides would regulate.
[C2.5] And what would PRO’s proposed tests reveal here? Swap gender signals and the formula returns the same ranking by construction. Yet managers may systematically mark women down on leadership, or the weights may reward experience women had fewer opportunities to acquire. Pooling comparable rounds can help uncover those patterns, but that requires examining the underlying grades and promotion outcomes whether the panel uses a spreadsheet or a pencil.
[C2.6] That’s why I’d spend the compliance budget on recording and comparing criteria and outcomes across both methods. PRO says governments could require those records too. Good. Now justify the additional high-risk duties triggered by putting the arithmetic into software.
[C2.7] If testing the formula is cheap because the answer is obvious, it adds little. If testing means investigating the fairness of the whole process, why let the panel avoid that investigation by doing the sums itself?

## Turn 5: PRO Pressure Questions

- model: claude-opus-5-6-high
- raw_words: 85
- clipped_words: 85
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: [C2.5], [C2.1]
- missing_claim_id_refs: (none)

[P3.1] Q1: Your spreadsheet panel in [C2.5] may "systematically mark women down," and its weights may reward experience women were denied. If weighted scores can carry that bias into every promotion ranking, why does being able to redo the arithmetic justify exempting the tool from mandatory bias testing?
[P3.2] Q2: Under [C2.1], who decides whether a system is reproducible, learns from past hiring, or screens out enough people to count? If it's the employer, what record would expose a wrong or self-serving answer before applicants are harmed?

## Turn 6: CON Pressure Questions

- model: gpt-6.3-astra-high
- raw_words: 61
- clipped_words: 61
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C3.1] Q1: If a promotion panel replaces its ranking spreadsheet with a printed scorecard and a calculator, at what point do your high-risk duties disappear, and what risk disappears with them?
[C3.2] Q2: If swapping gender signals leaves every score unchanged and even pooled promotion rounds are too small for reliable comparisons, what must the employer do to satisfy your mandatory bias test?

## Turn 7: PRO Rebuttal 2

- model: claude-opus-5-6-high
- raw_words: 318
- clipped_words: 318
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6], [P4.7], [P4.8]
- cited_claim_ids: [C2.1], [C2.5]
- missing_claim_id_refs: (none)

[P4.1] A1: The tool-specific duties end when software no longer scores, ranks or recommends candidates. What disappears is the risk software adds: a wrong weight, broken formula or quiet update repeated across every ranking that uses it, under the authority of a computed score. The managers' own bias remains, and discrimination law still covers it. For twelve candidates and one spreadsheet, that added risk is modest, but so is the work: save the weights, inputs, version and results, and check them.
[P4.2] A2: Report the result honestly: no direct gender effect found, group comparison inconclusive. Then check whether each criterion and weight is genuinely job-related, preserve the individual scores, and repeat the comparison as rounds accumulate. A testing duty demands a competent search, not statistical certainty. "Inconclusive" is a finding that keeps the file open; it is never a certificate of fairness.
[P4.3] Those answers expose how narrow CON's objection has become. Its best case is a tiny panel that swaps a spreadsheet for a calculator. Perhaps one will. But a large employer sorting thousands of applicants cannot retreat to pencils without surrendering the reason it bought the software.
[P4.4] A rule should be judged mainly by where the decisions are, not by its smallest edge case.
[P4.5] CON's replacement line has a far bigger gap. [C2.1] looks to whether scores can be "independently reproduced from disclosed rules." But reproducibility proves consistency, not fairness. [C2.5] admits that published weights "may reward experience women had fewer opportunities to acquire."
[P4.6] A perfectly reproducible formula can therefore exclude women perfectly reproducibly, and passing CON's check would count in its favor.
[P4.7] So compare the errors. Under the motion, some simple tools get a modest check they may not have needed. Under CON's filter, a biased tool can look transparent, avoid mandatory testing, and keep ranking people. The first mistake costs an employer some paperwork.
[P4.8] The second costs workers promotions they may never learn they were wrongly denied.

## Turn 8: CON Rebuttal 2

- model: gpt-6.3-astra-high
- raw_words: 283
- clipped_words: 283
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6], [C4.7]
- cited_claim_ids: [P4.1], [P4.2]
- missing_claim_id_refs: (none)

[C4.1] A1: It doesn’t by itself. Reproducibility tells us where to look for bias. If the disclosed weights fully explain the ranking, examine the weights and the grades they amplify. I’d require employers to document why those criteria matter for the job and compare scores and outcomes whether managers use software or paper.
[C4.2] At scale, even a reproducible screener triggers mandatory testing.
[C4.3] A2: Regulators set the thresholds and decide disputed cases. Before deployment, employers claiming an exemption must file the scoring rules, a worked example, documentation showing how the rules were derived, and projected screening volume. Regulators can check those claims against the tool before use. If the employer cannot substantiate its claim, full duties apply.
[C4.4] That filing takes work. But compare it with PRO’s recurring obligations where our policies actually differ. PRO says to count decisions. Don’t credit the blanket rule for thousands of screening decisions both approaches cover.
[C4.5] Take the extra risk PRO identifies in [P4.1]: a broken formula doubles a weight. Checking the calculation against the approved scorecard catches that error. Swapping gender signals can miss it entirely, and group comparisons may remain inconclusive for years. PRO has made a case for checking arithmetic.
[C4.6] Now suppose the formula applies the weight perfectly, but the experience it rewards has little bearing on the job. PRO’s strongest safeguard in [P4.2] is requiring managers to justify that weight. Yet PRO explicitly lets managers drop that safeguard by printing the scorecard and doing the sums themselves.
[C4.7] That choice recurs wherever departments rank shortlists for promotion. The danger for workers is that the managers most reluctant to defend their criteria have the strongest incentive to switch. Make them answer for those criteria whichever method they choose.

## Turn 9: PRO Closing

- model: claude-opus-5-6-high
- raw_words: 213
- clipped_words: 213
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5], [P5.6]
- cited_claim_ids: [C4.2], [C4.3]
- missing_claim_id_refs: (none)

[P5.1] CON's case has moved a long way toward the motion. By [C4.2], even a reproducible screener at scale faces mandatory testing. By [C4.3], an employer wanting out must file its rules, derivation, a worked example and projected volume, then have regulators check the tool. That is high-risk treatment with an exit door.
[P5.2] So the dispute is what waits behind that door: a tool that ranks people for promotion, cleared because its arithmetic can be repeated. Yet a filing made before deployment describes what an employer expects. It cannot show whom the tool actually passes over. Only continuing tests and preserved records can.
[P5.3] CON's last stand is the manager who prints the scorecard to avoid defending it. Take that manager seriously. He is a reason to demand better records of human judgment too, which this motion never prevents. He is no reason to excuse the software that stays in use.
[P5.4] We do not abandon a safeguard because someone might walk around it; we close the path.
[P5.5] Remember the applicant who sees only a rejection. She cannot challenge a weight she never knew existed. Her employer chose the tool, profits from it, and alone can examine it. Between those two people, the duty to look belongs to the one who can see.
[P5.6] Make it mandatory.

## Turn 10: CON Closing

- model: gpt-6.3-astra-high
- raw_words: 184
- clipped_words: 184
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4], [C5.5]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C5.1] PRO asks what waits behind the exit door. Here’s the answer: a continuing duty to justify promotion criteria, preserve scores, and compare actual outcomes. The employer exits the software-specific regime. It never exits scrutiny.
[C5.2] Take the woman denied a promotion because a panel overvalues experience she had little chance to acquire. Under our rule, the panel must defend that weight and examine whom it passes over. Under PRO’s rule, whether she gets that protection turns on who adds up the scores.
[C5.3] PRO says we can close that gap by extending those duties to human decisions too. Do it. Now ask what the blanket high-risk designation adds for her. If the spreadsheet faithfully applies the approved weights, the inquiry that matters is already mandatory.
[C5.4] If it doubles a weight by mistake, check the calculation against the scorecard. A bias test can miss that error entirely.
[C5.5] PRO cannot count thousands of mass screening decisions to justify the difference. Both sides mandate testing there. Where the policies diverge, only one guarantees that the duty to investigate follows the promotion decision even when the software disappears. Vote CON.

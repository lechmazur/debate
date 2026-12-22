# Debate prop_0633__gpt-6.3-astra-high__claude-opus-5-6-high__s1__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0633
- proposition: Governments should require large employers to treat algorithmic hiring and promotion tools as “high-risk,” including mandatory bias testing and audit trails.
- model_pro: gpt-6.3-astra-high
- model_con: claude-opus-5-6-high
- side_swap: True

## Turn 1: PRO Opening

- model: gpt-6.3-astra-high
- raw_words: 282
- clipped_words: 282
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] A worker passed over for promotion knows who got the job. She may never know that a ranking tool put her below the cutoff before a manager read her file. She certainly cannot see whether the same thing happened to hundreds of colleagues. The employer is in a position to find out.
[P1.2] That’s where the legal duty to check belongs.
[P1.3] Suppose a large retailer trains a model to recommend future managers by looking for traits shared by employees it promoted in the past. The model rewards uninterrupted service. It may systematically downgrade employees who took parental leave, even when their teams performed just as well. Give every regional manager the same ranking tool and one bad assumption becomes company policy.
[P1.4] Governments should classify tools that materially influence hiring or promotion as high-risk. Require large employers to test for bias before deployment, after significant changes, and periodically in use. Compare who advances across relevant groups and check whether the criteria driving disparities actually predict job performance. A disparity triggers investigation, not a quota.
[P1.5] Require a secure, time-limited audit trail showing which version ran, what score each candidate received, which cutoff applied, and whether a manager overrode it. Testing can flag a pattern. Records let investigators trace it to particular decisions and identify whose application deserves another look.
[P1.6] Human judgment can be biased too. Employers should welcome the opportunity to demonstrate that their tools improve on it. Large firms can spread testing costs across many decisions, just as they spread the savings from automation. Leave testing voluntary, though, and the firms least willing to look for problems can put the burden of uncovering a company-wide pattern on someone who sees only a single rejection.

## Turn 2: CON Opening

- model: claude-opus-5-6-high
- raw_words: 304
- clipped_words: 304
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6], [C1.7], [C1.8], [C1.9]
- cited_claim_ids: [P1.3]
- missing_claim_id_refs: (none)

[C1.1] Take the retailer in [P1.3] and delete the software. Its regional managers still favor uninterrupted service, but now the preference lives in their heads. Mothers are still passed over. Under this motion, that retailer owes no bias test and keeps no audit trail.
[C1.2] The mandate attaches to the tool, not the discrimination.
[C1.3] That is the proposal's central defect. It places its heaviest burden on the method that already leaves the most evidence. A scoring model can be rerun, compared and corrected. A manager's hunch that someone "isn't leadership material" cannot.
[C1.4] Make the measurable method legally hazardous and the unmeasured one free, and cautious employers will drift toward the hunch, or keep a tool but insist it was merely advisory.
[C1.5] PRO's trigger, tools that "materially influence" decisions, invites exactly that move. New York City has already tried mandatory bias audits for automated hiring tools. Employers largely judged for themselves whether their tools were covered, and researchers found few posted audits. The least willing firms, the ones PRO worries about, had an easy exit.
[C1.6] The conscientious paid.
[C1.7] Nor does a passed test mean a fair tool. Promotion pools are often small, so disparities by group can be statistical noise or hide real bias. Different fairness measures can conflict, and someone must choose which one counts. Vendors will design to the chosen metric, and employers will wave the resulting certificate at the worker who was wrongly rejected.
[C1.8] Mandatory testing can hand a bad system official-looking cover.
[C1.9] Discrimination law should follow the harm. In the United States and many other countries, an employer is already liable for unjustified discriminatory outcomes, whether they come from an algorithm, a written exam or a supervisor. Strengthen enforcement of that rule and every rejected worker benefits. Adopt this motion, and protection depends on whether a computer happened to be in the room.

## Turn 3: PRO Rebuttal 1

- model: gpt-6.3-astra-high
- raw_words: 285
- clipped_words: 285
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P2.1] CON says a scoring model “can be rerun.” Rerun which version, on whose applications, with what cutoff? If the vendor updated the model and the retailer kept only the names of the people promoted, stronger enforcement cannot recover the missing evidence. CON takes for granted the very records our mandate would preserve.
[P2.2] Discrimination law still applies to managers who go back to hunches. But why would large employers give up the savings of screening thousands of applications to avoid testing a system CON says is easy to check? Some might. Those that keep the software can spread the cost of testing across thousands of decisions.
[P2.3] Calling a tool “advisory” changes nothing if it determines whose file a manager sees. CON’s New York example illustrates the danger of letting employers judge their own coverage. Give inspectors authority to check screening settings and shortlist procedures against employers’ claims. If managers routinely see only the top twenty names, the ranking plainly matters.
[P2.4] Now take CON’s strongest objection: a promotion pool too small for reliable group statistics. Compare how the model scores otherwise identical employee files with and without a break for parental leave. That test won’t tell you how many mothers lost promotions. It can tell you whether the system penalizes leave, even in a year with only one vacancy.
[P2.5] The retailer can then investigate whether that penalty predicts anything about managing a store.
[P2.6] Require employers to document what their tests could and couldn’t establish. Give them no immunity for passing. CON worries a worker might face a misleading certificate. Under CON’s alternative, she could face an equally confident denial with no record to challenge it.
[P2.7] If we want stronger enforcement, give investigators something they can actually check.

## Turn 4: CON Rebuttal 1

- model: claude-opus-5-6-high
- raw_words: 303
- clipped_words: 303
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6], [C2.7], [C2.8]
- cited_claim_ids: [P2.1], [P2.4], [P2.6], [P2.3]
- missing_claim_id_refs: (none)

[C2.1] PRO's best argument is that investigators need records. Agreed. But a rejected mother needs them just as badly when a regional manager passed her over on instinct. [P2.1] makes a case for preserving evidence of promotion decisions.
[C2.2] It gives no reason to require it only when software was involved.
[C2.3] Asked about employers retreating to hunches, PRO answers, "Some might," then relies on the savings from screening "thousands of applications." That may hold for entry-level hiring. It fails for promotions, the setting of PRO's own example. By [P2.4], we're discussing a year with "only one vacancy."
[C2.4] Nobody needs software to survive a handful of internal candidates. There the savings are thin, the compliance burden is real, and dropping the tool is easy. The retailer goes back to managers' instincts, and the audit trail disappears with the software.
[C2.5] Now consider PRO's repair for small pools: compare identical files with and without a leave break. Suppose the leave field is removed, but the model rewards annual sales totals and recent training. A mother away for five months has lower totals and fewer courses. Her real file isn't identical to anyone's.
[C2.6] The paired test changes only the leave entry, finds no penalty, and the tool passes while she still loses. The test catches the bias its designer already suspected and can miss the one hiding in ordinary-looking data.
[C2.7] [P2.6] says employers must document such limits. That footnote won't help her, because nobody documents a proxy they never noticed.
[C2.8] Finally, [P2.3] sends inspectors to examine screening settings and shortlist procedures to establish whether a ranking "plainly matters." Every hour spent there is spent proving that a computer counted, before anyone asks whether mothers were treated unfairly. Enforcement should start with that second question, whoever or whatever made the decision. PRO's mandate makes her protection wait on the first.

## Turn 5: PRO Pressure Questions

- model: gpt-6.3-astra-high
- raw_words: 61
- clipped_words: 61
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P3.1] Q1: If the retailer uses one model across hundreds of stores, why count vacancies one store at a time when assessing how widely it can spread testing costs?
[P3.2] Q2: In your sales example, why would waiting for a complaint be more likely to uncover the hidden penalty than requiring the retailer to compare promotion rates and investigate what drives any gap?

## Turn 6: CON Pressure Questions

- model: claude-opus-5-6-high
- raw_words: 84
- clipped_words: 84
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: [P2.1], [P3.2]
- missing_claim_id_refs: (none)

[C3.1] Q1: [P2.1] says enforcement fails without records. If the same retailer promotes store managers entirely on regional managers' instincts, what evidence does your mandate give a mother passed over there, and why does she deserve less than one ranked by software?
[C3.2] Q2: You now ask the retailer to "compare promotion rates and investigate what drives any gap" [P3.2]. Since that comparison works whether a model or a manager made the choice, what justifies making the duty disappear when the employer switches the software off?

## Turn 7: PRO Rebuttal 2

- model: gpt-6.3-astra-high
- raw_words: 289
- clipped_words: 289
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6], [P4.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P4.1] A1: None from this mandate if managers decide entirely on instinct. She deserves no less protection, and I’d support requiring managers to record their reasons too. But even a candid explanation from the manager who picked the winner won’t tell another employee why an automated screen kept her off the shortlist.
[P4.2] A2: I wouldn’t end the duty to compare promotion rates when the software goes off. What disappears is the opportunity to test a common scoring rule before it costs anyone a promotion, then trace its effects across every store that used it. That opportunity justifies a specific duty wherever it exists.
[P4.3] Take CON’s example of annual sales. Changing a leave entry alone could indeed miss the penalty. But the retailer needn’t guess which input to change first. Across stores filling comparable positions, it can check whether employees returning from leave disproportionately drop out at the ranking stage.
[P4.4] If they do, investigators can examine what drove those scores. Did the model reward higher sales per month worked, or simply more months worked? Does the latter actually predict better management?
[P4.5] Even a universal requirement to compare final promotion rates wouldn’t answer those questions. A disparity could arise in the rankings, in managers’ overrides, or both. Locating the problem tells the retailer what to fix and whose files to reopen.
[P4.6] And CON counts vacancies one store at a time while charging each store the cost of testing. When headquarters buys one ranking system for hundreds of stores, it can test that system centrally. One vacancy per store hardly makes that investment uneconomical.
[P4.7] CON has made a good case for extending safeguards to human decisions. It’s a poor reason to let headquarters distribute a scoring rule companywide without checking what it does.

## Turn 8: CON Rebuttal 2

- model: claude-opus-5-6-high
- raw_words: 322
- clipped_words: 322
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6], [C4.7], [C4.8]
- cited_claim_ids: [P4.6], [P4.1], [P4.2], [P4.3], [P4.5]
- missing_claim_id_refs: (none)

[C4.1] A1: You shouldn't. A central model can be tested centrally, and [P4.6] is right that the testing bill can be spread. But the bill was never the whole deterrent. A "high-risk" label also brings audits, inspections and a stored record of every score, all avoidable by returning the decision to regional managers.
[C4.2] Cheap testing doesn't close that exit.
[C4.3] A2: It wouldn't. Comparing promotion rates beats waiting for a complaint, which is why enforcement should start with outcomes. But that comparison needs no algorithm to trigger it.
[C4.4] PRO now agrees. Asked what this mandate gives a mother passed over on instinct, [P4.1] answers: "None." Asked whether the duty to compare rates should end when the software goes off, [P4.2] says no. Those are admissions that the motion draws its line in the wrong place. PRO would "support" protecting her too, but the proposition doesn't.
[C4.5] What remains is one claimed advantage: testing a shared rule "before it costs anyone a promotion." Look at what happened to it. [P4.3] concedes the paired test could miss the sales penalty, then proposes checking whether returning employees "disproportionately drop out at the ranking stage." If that pattern comes from live decisions, those women have already lost.
[C4.6] The hidden proxy is caught by watching outcomes, the very method that works without a special category for software.
[C4.7] [P4.5] says final rates can't show whether rankings or overrides caused the gap. True, so investigators should demand records of how the shortlist was made, whether by a score or a phone call between managers. Tracing the cause is a reason to preserve evidence of decisions, not to single out one kind.
[C4.8] PRO calls this a good case for "extending safeguards." But a rule that burdens the traceable method and exempts the untraceable one doesn't wait neutrally for extension. It pays employers to move decisions where nobody can check them. The retailer can switch off the model, keep the bias, and comply perfectly.

## Turn 9: PRO Closing

- model: gpt-6.3-astra-high
- raw_words: 181
- clipped_words: 181
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P5.1] CON says that by the time we see who drops out of the rankings, “those women have already lost.” Only if the first ranking has to count.
[P5.2] Before the next promotion round, the retailer can run its proposed model on past candidate files from across its stores. Who would have fallen below the cutoff? If employees returning from leave disproportionately drop out, check whether the model rewards higher sales per month or simply more months worked. That test can expose a penalty the retailer never thought to look for, before the model determines a single shortlist.
[P5.3] CON wants records of how every shortlist was made. For software, that means preserving the scores, the cutoff and the model version. That’s an audit trail. What CON leaves optional is whether anyone tests the rule before using it.
[P5.4] Some employers may switch back to managers. But CON concedes that large employers can spread testing costs across stores. The possibility that some employers walk away hardly justifies letting every large employer that keeps the software use its next round of applicants as the trial run.

## Turn 10: CON Closing

- model: claude-opus-5-6-high
- raw_words: 215
- clipped_words: 215
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4], [C5.5], [C5.6]
- cited_claim_ids: [P5.2], [P5.4], [P4.1]
- missing_claim_id_refs: (none)

[C5.1] Grant PRO its best test. Before the next round, the retailer runs its model on past candidate files and discovers that women returning from leave fall below the cutoff [P5.2]. Good. What does this motion then make easiest?
[C5.2] Switch off the model. Send the decision back to the regional managers whose past promotions taught it to prize uninterrupted service. The same women lose, for the same reason, and the duty to test and keep records is gone.
[C5.3] PRO says "some employers may switch back" [P5.4], as if that were a small leak. But the likeliest to leave are those with the most to hide, and they leave for the place where bias is hardest to prove. Spreading the testing bill across stores doesn't change that, because what they are escaping is scrutiny.
[C5.4] Those same past files could also show whether managers had been passing over returning mothers all along. This motion never requires anyone to look.
[C5.5] Asked what it gives a mother rejected on instinct, PRO answered: "None from this mandate" [P4.1]. She "deserves no less protection," PRO said, and that is precisely the standard this proposal fails. Make employers answer for unfair promotions, however they are made. Don't write a law that a biased company can satisfy by turning off the computer.
[C5.6] Vote CON.

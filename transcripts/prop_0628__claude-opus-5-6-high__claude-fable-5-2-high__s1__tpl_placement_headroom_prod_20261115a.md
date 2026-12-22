# Debate prop_0628__claude-opus-5-6-high__claude-fable-5-2-high__s1__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0628
- proposition: Governments should require frontier AI model developers to complete and publish standardized pre-deployment safety evaluations, with penalties for noncompliance.
- model_pro: claude-opus-5-6-high
- model_con: claude-fable-5-2-high
- side_swap: True

## Turn 1: PRO Opening

- model: claude-opus-5-6-high
- raw_words: 335
- clipped_words: 335
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6], [P1.7], [P1.8]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] Right now, the company racing to release a frontier model decides which dangers to test for, how hard to look, what to disclose, and whether a bad result delays launch. No one else gets a vote. We would never let a drug maker or an aircraft manufacturer operate that way, and those industries are trusted largely because we don't.
[P1.2] Voluntary commitments are not enough, because they fail exactly when they matter. Leading labs already run evaluations for cyberattack capability, biological misuse, and deceptive behavior, so the work is feasible. But developers have released major models with safety documentation arriving late or thin. When a rival is about to launch, a promise without a penalty becomes a cost only the conscientious pay.
[P1.3] A binding rule reverses that: the careful lab no longer loses ground to the careless one.
[P1.4] Each part of this proposal does necessary work. Standardization makes results comparable; today, two labs can both claim "extensive testing" and mean entirely different things. Publication lets independent researchers, customers, and governments challenge weak methods and spot what a company missed. Pre-deployment timing matters because release can be irreversible: once open weights are downloaded, no recall exists.
[P1.5] Penalties turn all of this from public relations into obligation.
[P1.6] Notice how modest this is. It is not a ban, and it does not require government to approve every model. It covers frontier developers, a handful of extraordinarily well-funded companies, not a student fine-tuning a chatbot. Publishing evaluations does not mean publishing a recipe for a weapon; a report can state that a dangerous capability was found and how it was mitigated while withholding hazardous specifics.
[P1.7] Evaluations are imperfect, but that argues for shared standards that improve under scrutiny, not for private ones nobody can inspect. Crash tests didn't start perfect either. They made cars safer because manufacturers had to face the results in public.
[P1.8] If a company cannot show what it checked before releasing a powerful system to millions, the public deserves to know before launch, not after the harm.

## Turn 2: CON Opening

- model: claude-fable-5-2-high
- raw_words: 299
- clipped_words: 299
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6]
- cited_claim_ids: [P1.7], [P1.6]
- missing_claim_id_refs: (none)

[C1.1] The crash-test analogy [P1.7] is where this proposal breaks. A crash test works because we know what a crash is: fixed physics, a known failure, a dummy that cannot learn the exam. Frontier AI has none of that. Nobody can yet say which test reliably shows a model won't help build a pathogen or deceive its operators; results swing with prompting, scaffolding, and how hard the evaluator tries.
[C1.2] Freeze that immature science into a legally mandated standard and you don't get safety. You get a certificate.
[C1.3] First, standardized tests become targets. The better analogy is emissions testing: a fixed, known-in-advance protocol, and manufacturers engineered cars to pass the test rather than clean the air. A model is far easier to tune to a published benchmark than an engine. Worse, the dangers that matter are novel ones no standard battery anticipated, and legal standards update on a legislative clock while capabilities move in months.
[C1.4] Second, mandatory publication with penalties punishes looking. Today a lab's best red-teamers hunt for the worst behavior they can find. Make every finding a public document and a litigation exhibit, and the rational instruction from counsel is: run the required tests, nothing more. The floor becomes the ceiling.
[C1.5] Third, by the proposition's own concession, the rule "does not require government to approve every model" [P1.6]. So a developer can publish an alarming result and launch anyway. What's left is a paperwork duty, one giant incumbents absorb easily, and one that hands them a shield: "we passed the government's test." False assurance is worse than honest uncertainty.
[C1.6] The real choice isn't mandate versus nothing. Liability for harms, confidential reporting to expert auditors, incident disclosure, and whistleblower protection target outcomes rather than rituals. PRO must show that a standardized, published checklist finds danger rather than merely documenting diligence.

## Turn 3: PRO Rebuttal 1

- model: claude-opus-5-6-high
- raw_words: 313
- clipped_words: 313
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7], [P2.8], [P2.9], [P2.10]
- cited_claim_ids: [C1.3], [C1.5], [C1.4], [C1.6], [C1.2], [C1.1]
- missing_claim_id_refs: (none)

[P2.1] CON's best analogy belongs to us. The emissions scandal [C1.3] broke because there was a public standard to cheat against: independent researchers compared real-world driving with official limits, found the gap, and penalties followed. Without a standard, there is no violation and no scandal, just dirty air. Nobody responded by letting carmakers grade their own exhaust in private.
[P2.2] That private grading is where frontier AI stands today.
[P2.3] CON then says publication is both too weak and too strong. In [C1.5], an alarming result is mere "paperwork" a developer can shrug off. In [C1.4], it is so dangerous that lawyers will shut down the red team. Both cannot be true.
[P2.4] If disclosure frightens counsel, it changes behavior, and launching over a published red flag becomes a decision the company must defend to customers, regulators, and courts.
[P2.5] Nor does the motion punish looking. Penalties attach to noncompliance, not to bad findings. What makes a finding a "litigation exhibit" is liability, which is CON's own remedy [C1.6]. Under liability alone, the safest file is an empty one.
[P2.6] A testing mandate makes the empty file illegal.
[P2.7] "Freeze" [C1.2] is CON's word, not the motion's. A standard can require open-ended red-teaming, disclosure of prompting and scaffolding, and an account of how hard evaluators tried, with technical experts updating the methods. If results swing with effort, as [C1.1] says, that is precisely why the public must see the effort. Uncertainty hidden inside a company is not "honest uncertainty."
[P2.8] Finally, look at when CON's alternatives act. Liability and incident disclosure arrive after someone is hurt. Confidential reporting leaves outsiders unable to check whether the auditors missed something. Whistleblowers need a duty whose breach they can report.
[P2.9] Each works better on top of this rule, and none replaces it.
[P2.10] CON asks for proof that tests catch every danger. The real comparison is imperfect evidence before release, or a lawsuit after it.

## Turn 4: CON Rebuttal 1

- model: claude-fable-5-2-high
- raw_words: 330
- clipped_words: 330
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6], [C2.7], [C2.8], [C2.9], [C2.10], [C2.11]
- cited_claim_ids: [P2.1], [P2.3], [P2.5], [P2.4], [P2.7], [P1.4], [P2.8], [P1.6]
- missing_claim_id_refs: (none)

[C2.1] PRO's emissions story [P2.1] proves my case. The cheating cars passed the official, published test for years. What caught them was someone measuring real exhaust on a real road: an outcome check, not the standardized protocol. The standard supplied the false assurance, and outcome monitoring supplied the truth.
[C2.2] That is the split between PRO's model and mine.
[C2.3] The supposed contradiction [P2.3] dissolves once you ask which behavior is cheapest to change. Launching is worth billions, and skipping the extra red-team sprint costs nothing. So publication is weak against launch and strong against discovery. Firms won't cancel the release.
[C2.4] They'll cancel the search that might produce the alarming paragraph. Both of my claims are true at once.
[C2.5] PRO says penalties attach to noncompliance, not findings [P2.5]. But PRO also boasts that a published red flag must be defended in "courts" [P2.4]. So findings do become exhibits, and the mandate guarantees they are public ones. Liability doesn't reward the "empty file" either.
[C2.6] Under negligence, failing to test is how you lose. The empty file is illegal only up to the required battery, so the incentive to stop exactly there remains.
[C2.7] On "freeze," PRO retreats [P2.7]. Now the standard is open-ended red-teaming with methods experts continually revise. Then what is standardized? PRO faces a dilemma:
[C2.8] - A battery fixed enough to compare labs and penalize violators is fixed enough to train against.
[C2.9] - A standard flexible enough to track the science loses the comparability [P1.4] promised and reduces the penalty to enforcing "show your effort."
[C2.10] On timing [P2.8], confidential reporting to expert auditors happens before deployment, and liability deters before harm, which is its whole function. PRO objects that outsiders can't check auditors. But PRO's own reports withhold "hazardous specifics" [P1.6], so outsiders can't check the part that matters under their model either.
[C2.11] Imperfect evidence before release is not what is on offer. PRO is offering a gameable public certificate, where I am offering expert scrutiny with consequences tied to what actually happens.

## Turn 5: PRO Pressure Questions

- model: claude-opus-5-6-high
- raw_words: 84
- clipped_words: 84
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: [C2.10], [C2.4], [C2.6]
- missing_claim_id_refs: (none)

[P3.1] Q1: You say confidential reporting to auditors "happens before deployment" [C2.10]. Is that reporting mandatory, with penalties for refusal? If yes, you've conceded compulsory pre-deployment evaluation and dispute only publication; if no, what stops the reckless lab from simply declining?
[P3.2] Q2: You say firms will "cancel the search" [C2.4] because findings become exhibits, yet "failing to test is how you lose" under negligence [C2.6]. If liability punishes under-testing, why wouldn't that same liability keep labs searching beyond the required battery once the mandate exists?

## Turn 6: CON Pressure Questions

- model: claude-fable-5-2-high
- raw_words: 77
- clipped_words: 77
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: [P2.7], [P1.4], [P1.6]
- missing_claim_id_refs: (none)

[C3.1] Q1: Under your standard of "open-ended red-teaming" with methods experts keep updating [P2.7], what exact, measurable failure triggers a penalty? If it is a fixed battery, why can't labs train to it; if it isn't, where is the comparability [P1.4] promised?
[C3.2] Q2: A developer publishes an alarming result, withholds the "hazardous specifics" [P1.6], and launches anyway. What in the motion stops that release, and how does any outsider verify the mitigation claim they aren't allowed to see?

## Turn 7: PRO Rebuttal 2

- model: claude-opus-5-6-high
- raw_words: 317
- clipped_words: 317
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6], [P4.7], [P4.8], [P4.9], [P4.10]
- cited_claim_ids: [C2.7], [C2.1], [C2.4], [C2.6]
- missing_claim_id_refs: (none)

[P4.1] A1: Four failures trigger a penalty: launching without completing the evaluation, skipping a required risk domain, omitting required disclosures, or falsifying results. None depends on a score. Standardize the domains, core tests, and reporting of methods; keep specific test items unseen and let open-ended probing vary. Financial audits work this way: common rules, comparable statements, and no advance notice of which invoices get pulled.
[P4.2] The dilemma in [C2.7] assumes comparability requires a published answer key. It requires common questions and visible effort.
[P4.3] A2: Nothing in the motion automatically blocks that release. What it ends is the silent release. Outsiders can't verify every withheld detail, but they can see that a danger was found, how it was tested, and what safeguard is claimed. Then they can attack that safeguard once the model ships, and a falsified claim carries a penalty.
[P4.4] Under confidential reporting, they wouldn't know there was a claim to attack.
[P4.5] That is why [C2.1] helps us. Yes, road testing caught the cheating cars. But a road reading meant something only because there was an official claim to compare it with. Outcome checks need a baseline, and publication supplies it.
[P4.6] CON treats the standard and the outside check as rivals; the scandal shows them working as partners.
[P4.7] CON's strongest remaining point is that labs will "cancel the search" [C2.4]. But [C2.6] says negligence punishes failing to test. That pressure doesn't vanish when a mandate arrives. Publication strengthens it, because a lab that stops at the minimum does so in full view of rivals, customers, and plaintiffs.
[P4.8] Today, a lab can stop at zero and nobody knows.
[P4.9] So compare the worst cases. Under our rule, a reckless lab does the required minimum and publicly owns the result. Under a system without mandatory publication, it launches, says "extensively tested," and the public learns otherwise from the damage. CON fears a false certificate.
[P4.10] We already have one: the company's word.

## Turn 8: CON Rebuttal 2

- model: claude-fable-5-2-high
- raw_words: 329
- clipped_words: 329
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6], [C4.7], [C4.8], [C4.9]
- cited_claim_ids: [P1.6], [P4.1], [P4.3], [P4.5], [P4.10]
- missing_claim_id_refs: (none)

[C4.1] A1: Yes. Reporting to expert auditors should be mandatory, with penalties for refusal, so the reckless lab cannot decline. That concedes nothing, because the motion requires *standardized* evaluations that are *published*, and I reject both. Auditors under confidentiality see everything, including the "hazardous specifics" [P1.6] that PRO's public never sees, and they tailor their probes to each model rather than run a common battery.
[C4.2] A2: Because the mandate redefines what negligence means. Negligence asks what a reasonable developer would have done. Once government specifies the official battery, completing it becomes the obvious answer, and "we met the federal standard" is the defense every lawyer reaches for. So the mandate lowers the liability reward for searching further, while publication raises the cost of each extra finding.
[C4.3] Both forces push toward the floor.
[C4.4] Now look at what PRO's answers gave up. On penalties, "None depends on a score" [P4.1]. On dangerous launches, "Nothing in the motion automatically blocks that release" [P4.3]. By PRO's own account, the motion therefore penalizes missing paperwork and never a dangerous model.
[C4.5] A lab can find something alarming, summarize it vaguely, ship, and be fully compliant.
[C4.6] PRO's rescue is the financial audit [P4.1], with unseen test items, probing that varies, and no advance notice. But that is my model. Financial auditors get confidential access to the books; the public gets an opinion letter, not the invoices. Everything that makes PRO's version resistant to gaming is the unstandardized, unpublished part.
[C4.7] What remains of the motion is the summary on top.
[C4.8] The emissions baseline [P4.5] makes the same point. The baseline was a hard legal limit on an outcome. PRO offers no limit, only a narrative.
[C4.9] That settles the worst-case comparison. PRO says we already have a false certificate, "the company's word" [P4.10]. The motion's worst case keeps that word and adds a government format, a compliance defense, and a reason to stop looking. Mine puts experts inside the lab and attaches consequences to what the model actually does.

## Turn 9: PRO Closing

- model: claude-opus-5-6-high
- raw_words: 222
- clipped_words: 215
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5], [P5.6], [P5.7]
- cited_claim_ids: [C4.1]
- missing_claim_id_refs: (none)

[P5.1] CON has now conceded that evaluation before launch must be mandatory, "with penalties for refusal" [C4.1]. Voluntary restraint is dead in this debate. What remains is one question: when the evaluators find something alarming, who gets to know?
[P5.2] CON's answer is the company and its confidential auditors. CON attacks our rule because an alarming model could still ship, but never says its auditors could stop one either. So picture the same dangerous launch under both systems. Under ours, the public sees that a danger was found and what safeguard is claimed.
[P5.3] Under CON's, the auditors know, the company knows, and everyone using the model is told nothing.
[P5.4] The other objections follow CON home. If completing an official evaluation hands lawyers a compliance defense, so does passing a mandatory secret audit, except that nobody outside can see how thin it was.
[P5.5] Even CON's favorite model gives the point away. Financial auditors examine private books, but they work to common standards, and public companies must publish audited statements. Investors don't see every invoice. They do see the accounts.
[P5.6] Confidential depth and public accountability belong together, and this motion supplies the half CON would remove.
[P5.7] A warning locked in a file protects the company. A published warning gives the rest of us a chance to act on it. [clipped]

## Turn 10: CON Closing

- model: claude-fable-5-2-high
- raw_words: 198
- clipped_words: 198
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4], [C5.5], [C5.6]
- cited_claim_ids: [P1.6], [P4.1], [P4.3]
- missing_claim_id_refs: (none)

[C5.1] PRO's closing question is "who gets to know?" Ask instead: know what? By PRO's own terms, the public receives a report that withholds the "hazardous specifics" [P1.6], carries penalties where "none depends on a score" [P4.1], and blocks no launch [P4.3]. That is not a warning the public can act on.
[C5.2] It is a company-authored summary, in a government format, which no outsider can verify.
[C5.3] And that summary is the only thing the motion adds. Mandatory expert scrutiny before launch is common ground; I defended it without the motion's two defining words, standardized and published. A common battery is something to train against and to cite in court as the official standard of care. A tailored, confidential audit gives no lab a fixed list to stop at, and auditors see what PRO's public never will.
[C5.4] Publication makes each extra finding a public liability, so the search ends at the floor.
[C5.5] So weigh the same dangerous launch. PRO gives you a vague paragraph and a compliance defense. I give you experts who saw everything and liability for what the model actually does.
[C5.6] A rule that punishes missing paperwork but never a dangerous model buys reassurance, not safety. Reject it.

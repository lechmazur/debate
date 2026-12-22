# Debate prop_0199__qwen4-max-high__claude-opus-5-6-high__s1__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0199
- proposition: Open-weight advanced AI models should remain legal by default unless they cross clearly specified capability and misuse thresholds that trigger stronger safeguards.
- model_pro: qwen4-max-high
- model_con: claude-opus-5-6-high
- side_swap: True

## Turn 1: PRO Opening

- model: qwen4-max-high
- raw_words: 296
- clipped_words: 296
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6], [P1.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] Default legality is not a loophole; it is where the burden of proof belongs. Weights are files. A ban on publishing a file is prior restraint on mathematics, and it needs a demonstrated harm to justify it — not a hypothetical one. The proposition already concedes the hard part: when a model demonstrably crosses a capability line — reproducible uplift on weapons synthesis, autonomous replication, offensive cyber operations — stronger safeguards attach.
[P1.2] This is not regulation versus no regulation. It is whether the trigger is evidence of dangerous capability or the mere fact that someone can download.
[P1.3] Consider what default illegality actually buys. The capability does not vanish; it relocates. Open ecosystems today are where independent researchers probe failure modes, where red-teamers find jailbreaks that closed labs missed, where hospitals and small companies run models on data they are legally forbidden to send to an API. Make publication presumptively unlawful and you do not delete that capability — you keep it inside a handful of firms, and you delete the outside scrutiny.
[P1.4] Every safety case then rests on the developer grading its own homework.
[P1.5] Nor can the rule be enforced at the border of a file. Weights leak, fine-tunes proliferate, and a prohibition that criminalizes ordinary researchers while failing to stop determined proliferators is the worst possible allocation of enforcement.
[P1.6] The enforceable version of caution is exactly what we propose: specify the thresholds in advance, measure against them, and impose real obligations — evaluations, staged release, licensing, liability — on the systems that cross. That concentrates scarce regulatory attention where danger is concentrated, instead of spreading it across every student with a GPU.
[P1.7] The opposing rule must prevent a harm that thresholds do not, and do so without handing the future to whoever ignores the rule.

## Turn 2: CON Opening

- model: claude-opus-5-6-high
- raw_words: 307
- clipped_words: 307
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6], [C1.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] Publishing the weights of an advanced AI model is a decision nobody can take back. A closed model found to be dangerous can be patched, restricted, or shut off. An open one is already copied onto machines no regulator will ever see. That asymmetry should decide this debate, because the motion sets a legal default of "release unless a threshold is crossed" for the one form of deployment where discovering you were wrong comes too late.
[C1.2] PRO says stronger safeguards attach when a model "demonstrably crosses a capability line." Attach to what? Staged release cannot be staged backwards. Licensing cannot recall a torrent.
[C1.3] And a misuse threshold, which the motion expressly relies on, is typically crossed when someone misuses the model. By then the trigger is an autopsy.
[C1.4] Testing before release does not rescue the default. Evaluations show what testers managed to elicit that month, not what a model can do. Afterwards, outsiders fine-tune it, connect it to tools, and strip out its refusals, which researchers have repeatedly shown can be done cheaply. A model that scores just under the line on Monday can be pushed over it by Friday, and under this motion its release was lawful by default.
[C1.5] The better rule reverses the burden for advanced models only: before irrevocable release, the developer must affirmatively show that the model remains acceptably safe even after foreseeable modification. Uncertainty means wait. We already treat new drugs this way, and drugs can be recalled.
[C1.6] That rule leaves the student with a GPU and ordinary small models alone. Outside scrutiny survives through mandated researcher access and independent audits, and hospitals can run approved models on their own servers.
[C1.7] PRO warns that "weights leak" and "fine-tunes proliferate." Exactly. If control disappears at publication, the law must act before publication, and silence from an imperfect test must never count as permission.

## Turn 3: PRO Rebuttal 1

- model: qwen4-max-high
- raw_words: 292
- clipped_words: 292
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7], [P2.8], [P2.9]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P2.1] Notice what their standard actually requires: safety "even after foreseeable modification." They have already told us refusals can be stripped cheaply. Put those two sentences together and no advanced model ever passes. "Uncertainty means wait" becomes wait indefinitely — a ban wearing the costume of a burden of proof.
[P2.2] If some test could be passed, name it.
[P2.3] Their irreversibility argument proves too much. Closed weights leak, get distilled, get extracted; irreversibility is a property of information, not of a licence. Pre-approval therefore does not restore the recall they want — it decides only who may lawfully hold the file. The proliferator is untouched.
[P2.4] The hospital and the auditor are not.
[P2.5] "Attach to what?" Attaches before publication. Clearly specified thresholds are measured pre-release; crossing them means staged access, gated distribution, liability, mandatory red-teaming — not a torrent and a shrug. The autopsy is their invention, not the motion's.
[P2.6] The Monday-to-Friday fine-tune is not an argument against thresholds; it is an argument against pretending any release rule can freeze capability. Their approved model gets fine-tuned too. What changes on Friday is a person's conduct — and that person can be prosecuted, whether the weights were open or closed.
[P2.7] The drug analogy cuts against them. We regulate the pharmacy, not the pharmacology textbook: publishing a synthesis route is legal, manufacturing and selling is licensed. That is precisely our architecture — publication presumptively lawful, dangerous capability regulated.
[P2.8] Then look at what they offer as replacements. Hospitals may run "approved models"; researchers get "mandated access." Approved by whom? Access granted, rate-limited, logged and revocable by the very developer whose model is under examination.
[P2.9] That is not inspection of the artifact; it is a guided tour of the showroom. They have conceded our benefits and kept the leash.

## Turn 4: CON Rebuttal 1

- model: claude-opus-5-6-high
- raw_words: 310
- clipped_words: 310
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6], [C2.7], [C2.8], [C2.9]
- cited_claim_ids: [P2.1], [P2.5]
- missing_claim_id_refs: (none)

[C2.1] PRO asks me to name a test that could be passed. Here it is: before release, a qualified independent team strips the refusals, fine-tunes the model on hazardous material, connects it to tools, and measures whether it gives serious help toward mass harm beyond what is already available. A model passes when the dangerous capability isn't there to unlock. [P2.1] confuses removing a model's manners with giving it expertise.
[C2.2] Cheaply stripped refusals doom only models whose safety depended on refusals, and those are exactly the ones that should fail.
[C2.3] That also answers "their approved model gets fine-tuned too." Yes, but ours was judged in its modified state before anyone could download it.
[C2.4] Now look at what [P2.5] concedes. Thresholds are measured before publication, and crossing them means "gated distribution." So PRO accepts that some weights should not be freely published. What remains is who bears the risk when the evidence is inconclusive.
[C2.5] Under the motion, "we didn't find it" means "release it." And misuse thresholds, which the motion expressly includes, cannot be observed in a model nobody has yet used. That autopsy is written into the motion.
[C2.6] PRO's fallback for Friday's fine-tune is that the "person can be prosecuted." After an attack, perhaps, if he can be found. Prosecution punishes one user; it does not retrieve the model from the next.
[C2.7] Nor does the possibility of leaks make irreversibility irrelevant. A leak is a security failure we can work to prevent. Publication guarantees worldwide access on day one.
[C2.8] The textbook analogy fails because a textbook cannot troubleshoot your failed synthesis at midnight. Weights are a working tool.
[C2.9] Finally, "approved by whom?" An independent public evaluator, with researcher access set by law, not revocable by the developer. PRO's thresholds need a credible measurer too. The difference is that when that measurer says "we don't know," PRO publishes forever, and we wait.

## Turn 5: PRO Pressure Questions

- model: qwen4-max-high
- raw_words: 83
- clipped_words: 83
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P3.1] Q1: Your test fine-tunes on hazardous material — that inserts knowledge rather than revealing it. Since nearly any capable model can be taught dangerous expertise, name one model that passes, including the closed ones you would approve. If none passes, you are banning capability, not publication.
[P3.2] Q2: You accept gated distribution, so the clash is only inconclusive evidence. No evaluator can exhaust future fine-tunes — so what observation ever turns "we don't know" into permission? Name the exit condition, or concede indefinite wait.

## Turn 6: CON Pressure Questions

- model: claude-opus-5-6-high
- raw_words: 93
- clipped_words: 93
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: [P2.5]
- missing_claim_id_refs: (none)

[C3.1] Q1: You say thresholds are "measured pre-release" [P2.5], yet the motion requires capability *and misuse* thresholds. What misuse can be measured in a model nobody outside the lab has used, and if the answer is only predicted misuse, how is that not the precaution you call a ban?
[C3.2] Q2: An evaluator reports: "No threshold crossing found, but we cannot rule out that cheap fine-tuning would unlock serious weapons help." Under your default, is publication lawful that day, and if so, what exactly can anyone do when the answer turns out to be yes?

## Turn 7: PRO Rebuttal 2

- model: qwen4-max-high
- raw_words: 293
- clipped_words: 293
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P4.1] A1: Misuse is measured the way capability is — by trying. Red teams ask the model to plan attacks or write exploit code, and we record whether it gives uplift beyond a search engine. That is observed behaviour, not prophecy. Misuse thresholds also bite after release: staged deployment, incident reporting and abuse telemetry tighten distribution when real misuse appears.
[P4.2] Ours is a test with a pass condition; "uncertainty means wait" has none.
[P4.3] A2: Yes, lawful that day — "cannot rule out" is not a finding, and a default that collapses at the first unfalsifiable doubt is no default at all. But nothing is frozen. The publisher bears liability for negligent evaluation; distributors bear monitoring and reporting duties; and the moment someone demonstrates that cheap fine-tuning unlocks serious weapons help, a threshold is crossed — gated access, restricted hosting, and prosecution of the actor follow. Their evaluator writes that same sentence about their own approved model.
[P4.4] They do not remove the doubt; they turn it into a veto.
[P4.5] So the whole clash is a tie-break over irreducible doubt. They conceded gated distribution, which means they accept capability thresholds too; the only question is who eats the residual risk. Their answer is that everyone waits indefinitely, since no evaluator can exhaust future fine-tunes — and their own test inserts hazardous knowledge rather than finding it.
[P4.6] Ask what that veto buys. It cannot un-publish what is already circulating, and it cannot bind a foreign lab or a leaker. It can only take the lawful copy away from the hospital and the auditor, leaving every safety claim to the developer's own grading. A certain loss of scrutiny for a speculative gain in control is the worse trade — and the motion already buys the caution worth having.

## Turn 8: CON Rebuttal 2

- model: claude-opus-5-6-high
- raw_words: 331
- clipped_words: 331
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6], [C4.7], [C4.8], [C4.9], [C4.10]
- cited_claim_ids: [P4.3], [P4.1], [P4.6]
- missing_claim_id_refs: (none)

[C4.1] A1: The class that passes is advanced models whose fine-tuned version gives an attacker no serious help beyond the same hazardous material plus tools already public. A mid-sized model comparable to those already circulating is the obvious candidate. Feeding it hazardous data isn't cheating, because attackers will do exactly that; the test measures what the model adds to the data. Closed models needn't pass this test to operate, because their developers can still monitor, patch or withdraw them.
[C4.2] It governs irrevocable release.
[C4.3] A2: The exit condition is a completed protocol: an expert team, a fixed attacker budget of time, compute and data, and a preset safety margin. If the modified model stays below the margin, permission issues. Nobody must exhaust every future fine-tune. "We don't know" means the work is unfinished or the result falls inside the margin.
[C4.4] That is a finite test, not a veto.
[C4.5] Now compare PRO's answer. Told that cheap fine-tuning might unlock serious weapons help, [P4.3] says publication is "lawful that day." Not after one more week of testing. That day.
[C4.6] This isn't an "unfalsifiable doubt"; it names a specific, cheap experiment, and PRO's default lets the developer publish before anyone runs it.
[C4.7] And when the answer turns out to be yes? PRO offers "gated access" and "restricted hosting." Gate what? The weights are on thousands of private drives.
[C4.8] [P4.1] promises "abuse telemetry," but a model running offline in someone's basement reports to nobody. Every post-release safeguard PRO names works for closed systems and fails for open weights, the very thing this motion legalizes by default.
[C4.9] Foreign labs and leakers evade PRO's thresholds just as easily, so [P4.6] gives no reason to prefer them. Nor must auditors lose access, since the law can guarantee it.
[C4.10] So weigh the two errors. If we wait wrongly, a useful model arrives late. If PRO publishes wrongly, weapons help is permanently available to anyone. Only one of those mistakes can be corrected, and the law's default should never choose the other.

## Turn 9: PRO Closing

- model: qwen4-max-high
- raw_words: 189
- clipped_words: 189
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P5.1] Their test passes mid-sized models already circulating, and exempts closed models entirely. Read that twice: the capability they call catastrophic is already on those drives, and their rule leaves it there. So the veto does not remove dangerous capability from the world. It removes the lawful, inspectable copy, and leaves the rest with people who never asked permission.
[P5.2] That is why their weighing collapses. "If we wait wrongly, a useful model arrives late" understates the cost: the audits never run, the jailbreaks never found, the hospital that never keeps its data local. And waiting is not the reversible choice they claim. You cannot un-concentrate an industry; you cannot recover scrutiny that was illegal to perform.
[P5.3] The foreign lab and the leaker are untouched by their gate exactly as by ours — they conceded that, then called it a wash. It is not a wash. Their safety gain is purchased entirely from the compliant; their loss is paid entirely by the inspectors.
[P5.4] Thresholds bite on capability. Their veto bites on visibility. Our default keeps the danger where it can be seen, measured, and gated; theirs keeps it where it cannot.

## Turn 10: CON Closing

- model: claude-opus-5-6-high
- raw_words: 213
- clipped_words: 213
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4], [C5.5], [C5.6], [C5.7]
- cited_claim_ids: [P4.3], [P5.1]
- missing_claim_id_refs: (none)

[C5.1] PRO closes by saying its default keeps danger "where it can be seen, measured, and gated." Hold that sentence against the answer in [P4.3]. An evaluator warns that cheap fine-tuning might unlock serious weapons help. The experiment that would settle it has not been run.
[C5.2] PRO says publish that day.
[C5.3] That is danger released before it is measured, onto private drives where it cannot be seen, in copies that cannot be gated.
[C5.4] [P5.1] says our test passes models already circulating, so catastrophe is already out there. It has this backwards. Those models pass only if, even after hostile modification, they add no serious help to what attackers already have. The rule exists for the next model, the one that does.
[C5.5] Nor does waiting make scrutiny "illegal to perform." Under our rule, independent experts attack the model before release, with access guaranteed by law. The motion's default lets the public become the test.
[C5.6] Yes, delay has costs. A hospital may wait for a better model. But a delayed release can still happen tomorrow, while a mistaken one can never be undone.
[C5.7] So the question is what the law should say when nobody yet knows. PRO's answer is "publish." For a decision that cannot be reversed, the only responsible default is "finish the test first."

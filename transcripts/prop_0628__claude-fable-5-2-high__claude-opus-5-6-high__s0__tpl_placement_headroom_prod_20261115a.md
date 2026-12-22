# Debate prop_0628__claude-fable-5-2-high__claude-opus-5-6-high__s0__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0628
- proposition: Governments should require frontier AI model developers to complete and publish standardized pre-deployment safety evaluations, with penalties for noncompliance.
- model_pro: claude-fable-5-2-high
- model_con: claude-opus-5-6-high
- side_swap: False

## Turn 1: PRO Opening

- model: claude-fable-5-2-high
- raw_words: 300
- clipped_words: 300
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6], [P1.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] We do not let a company sell a car, a drug, or an airliner on the strength of its own promise that it's probably fine. Yet the most capable AI systems ever built, systems whose own makers warn of misuse in cyberattacks and weapons development, reach hundreds of millions of people under exactly that arrangement: voluntary testing, voluntarily disclosed, on the developer's timetable.
[P1.2] That arrangement fails for a structural reason, not because developers are villains. Frontier labs are in a race. Safety testing takes time, and time is the one thing a race punishes. When each lab chooses its own tests, its own thresholds, and whether to publish at all, the incentive is to test less, define "safe" generously, and disclose after launch, or never.
[P1.3] Voluntary commitments hold only until a competitor ships first. A legal requirement changes the game: nobody loses ground by testing, because everybody must.
[P1.4] Each word of the motion does work. Pre-deployment, because you cannot recall a model once its capabilities are in the world. Standardized, because results that cannot be compared tell regulators, customers, and insurers nothing; a crash-test rating matters because every car hits the same wall. Published, because the developer holds the most knowledge and the least incentive to share bad news, while the public carries the risk.
[P1.5] Penalties, because a rule without consequences is a press release.
[P1.6] The burden is narrow. "Frontier" means a handful of firms spending billions on training runs, not startups, hobbyists, or university labs. For them, a standardized evaluation is a rounding error in cost, and something the responsible ones already claim to do.
[P1.7] So the question is simple. If these evaluations are already happening, what is lost by making them comparable, public, and binding? And if they are not happening, why should anyone take safety on trust?

## Turn 2: CON Opening

- model: claude-opus-5-6-high
- raw_words: 316
- clipped_words: 316
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6], [C1.7], [C1.8]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] A crash test works because we know what a wall does to a car. Nobody yet knows what the wall is for a frontier model. That is the flaw at the heart of this motion: it makes a measurement compulsory, public, and punishable before the measurement works.
[C1.2] Consider how evaluations behave today. Results swing with the prompt, the tools attached, and the effort testers spend eliciting a capability. Models can absorb benchmark answers from training data, and some show signs of recognizing when they are being tested. Failing to elicit danger does not prove safety.
[C1.3] Standardize that, and you get a uniform number, not a reliable one.
[C1.4] Penalties then harden the mistake. Once the legal question is "did you complete the mandated test?", talent and money flow to that test, while the strange new risk nobody wrote into the rule goes unexamined. Regulations take years to revise; capabilities shift in months. Volkswagen's diesels passed standardized emissions tests because the test was predictable enough to cheat.
[C1.5] Publication makes it worse. In the gravest areas, cyberattack and biological misuse, a meaningful report shows what a model can do and where its safeguards bend. Publish it in full and you hand attackers a map. Redact it and the public receives a reassuring certificate with the important part missing.
[C1.6] So what is lost by making this binding, as PRO asks? Candor and adaptability. Labs that now probe for their worst failures would have every reason to look only where the statute points.
[C1.7] Rejecting this motion does not mean trusting promises. Governments can run confidential testing with expert evaluators, require reporting of serious incidents, protect whistleblowers, and hold developers liable for harm. Those tools chase actual danger and can change as the science does. This motion chases a document.
[C1.8] While the test is immature, a mandatory public result is not a safety measure; it is false confidence with a government seal.

## Turn 3: PRO Rebuttal 1

- model: claude-fable-5-2-high
- raw_words: 335
- clipped_words: 335
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7], [P2.8], [P2.9]
- cited_claim_ids: [C1.7]
- missing_claim_id_refs: (none)

[P2.1] Notice what CON conceded. Their alternative in [C1.7] has governments running "confidential testing with expert evaluators." That is mandatory pre-deployment evaluation. The claim that the science is too immature to test has therefore left the debate.
[P2.2] What remains is narrower: whether the tests should be standardized, and whether the public gets to see the results.
[P2.3] Take standardization first. CON says results "swing with the prompt, the tools attached, and the effort testers spend." That is right, and it is the case for a standard. If outcomes depend on how hard you look, the worst possible arrangement lets a racing developer decide how hard to look.
[P2.4] A standard fixes minimum elicitation effort, tooling, and independence. It sets a floor, not a ceiling. Nothing in the motion forbids a lab from probing further. It only forbids probing less.
[P2.5] Volkswagen is my example, not theirs. The company cheated because companies under commercial pressure cheat. It was caught because a standard existed to measure the cars against, and it paid dearly because penalties existed. Regulators responded by building better tests.
[P2.6] Nobody concluded that carmakers should grade their own emissions in private.
[P2.7] On publication, CON offers a false dilemma between a full attack map and an empty certificate. Labs already publish model cards that report risk levels and methodology without including exploit recipes. Operational detail goes to regulators, and findings go to the public. Aviation and pharmaceuticals handle this routinely.
[P2.8] CON's fear for "candor" also cuts against their own case. Their preferred tool is liability for harm, and nothing chills internal candor more than knowing every discovered flaw becomes a plaintiff's exhibit. Liability also arrives after the damage, which is useless for harms that cannot be undone.
[P2.9] As for "false confidence with a government seal": today the public gets confidence with a marketing seal, written by the seller. CON's regime replaces that with secrecy and asks the public to trust that someone, somewhere, checked. An imperfect measurement that everyone can scrutinize is better than a private one that nobody can.

## Turn 4: CON Rebuttal 1

- model: claude-opus-5-6-high
- raw_words: 323
- clipped_words: 323
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6], [C2.7], [C2.8], [C2.9], [C2.10]
- cited_claim_ids: [P2.4], [P2.7], [P2.9]
- missing_claim_id_refs: (none)

[C2.1] PRO says I conceded the debate by supporting confidential government testing. Look at who holds the pen. In my alternative, expert evaluators probe a model, follow surprises, and change methods as they learn. The motion requires *developers* to complete a standardized evaluation and publish it.
[C2.2] An immature science can support investigation. It cannot yet support a fixed public yardstick with penalties attached.
[C2.3] PRO sees the problem, which is why [P2.4] quietly adds "independence." That word is not in the motion. As written, the company under race pressure still runs the test and writes the report. PRO mocks carmakers grading their own emissions, then defends a rule under which developers grade themselves on a government form.
[C2.4] Next, the "floor, not a ceiling." PRO's opening told us that racing labs "test less" whenever they can. By that logic, the legal minimum becomes the target. And what is the right minimum elicitation effort?
[C2.5] PRO never says, because nobody knows. Fixing a number does not make it sufficient; it makes it a defense: "We ran the required test."
[C2.6] Volkswagen proves this. PRO says it was caught because a standard existed. But the cars *passed* the standardized test, for years. The deception surfaced when independent researchers measured them on real roads, outside the official procedure.
[C2.7] The standard gave the cheating its cover; open-ended probing broke it. That is precisely the choice before us.
[C2.8] On publication, [P2.7] sends operational detail to regulators and "findings" to the public. Then [P2.9] praises a measurement "everyone can scrutinize." Both cannot hold where it matters most. Without knowing what was tried and how safeguards failed, the public cannot check a bioweapons finding.
[C2.9] It is still trusting that someone, somewhere, checked, only now with an official-looking score.
[C2.10] If liability chills candor, compulsory publication of your own worst findings chills it more. And liability never stood alone: confidential testing addresses irreversible harm before release. My approach rewards finding the danger. PRO's rewards finishing the form.

## Turn 5: PRO Pressure Questions

- model: claude-fable-5-2-high
- raw_words: 87
- clipped_words: 87
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: [C1.7]
- missing_claim_id_refs: (none)

[P3.1] Q1: In your confidential-testing regime [C1.7], must a developer submit its model before deployment, and is refusal punished? If yes, what is left of your objection to mandates and penalties? If no, how is it anything more than the voluntary promise you say you reject?
[P3.2] Q2: Under your regime, what exactly does the public ever get to see? If the answer is nothing, how would any outsider catch a rushed or captured regulator, the way independent researchers caught Volkswagen by checking road results against published test figures?

## Turn 6: CON Pressure Questions

- model: claude-opus-5-6-high
- raw_words: 84
- clipped_words: 84
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: [P2.4], [P1.2], [P2.7]
- missing_claim_id_refs: (none)

[C3.1] Q1: You say a standard "fixes minimum elicitation effort" [P2.4]. For biological misuse, what is that minimum, and what evidence shows that a model passing it is safe rather than merely under-tested? If you cannot say, what exactly are developers being penalized for missing?
[C3.2] Q2: The motion has developers complete the evaluation, and "independence" appears nowhere in it. If racing labs "define 'safe' generously" [P1.2], why trust their self-run results, especially when the operational detail needed to check them goes only to regulators [P2.7]?

## Turn 7: PRO Rebuttal 2

- model: claude-fable-5-2-high
- raw_words: 297
- clipped_words: 297
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6], [P4.7], [P4.8]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P4.1] A1: The minimum is procedural: specialist red-teamers, a set amount of effort, full tool access, attempts with safeguards stripped, and comparison against what a novice achieves with ordinary internet search. A standards body sets the numbers and revises them. Does passing prove safety? No, and no test in any field does; drug trials do not prove a drug harmless.
[P4.2] The published evaluation is a disclosure, not a certificate. Developers are penalized for skipping the work, falsifying it, or hiding what it found, never for failing to prove a negative.
[P4.3] A2: I don't trust them, which is why three words in the motion exist. Standardized removes the developer's power to pick the test. Published exposes the result to rivals, academics, and journalists. Penalties make lying expensive.
[P4.4] That is how drug trials and financial accounts work: the company does the work on a protocol it did not write, and it answers for misstatements. The regulator holding operational detail is a second check, not a substitute for the first.
[P4.5] Both questions attack the motion for being imperfect: the floor might be too low, the developer might shade the result. Neither weakness is cured by CON's alternative. A confidential regulator must also decide how hard to look, and CON cannot name that number either. The difference is that under the motion, the decision is written down where critics can call it inadequate.
[P4.6] Under CON's regime, it lives in a file nobody outside may read.
[P4.7] Volkswagen settles this. Independent researchers exposed the cheating because published test figures existed to contradict. Take away the public number and those researchers have nothing to check.
[P4.8] Nothing in the motion stops governments from also running CON's open-ended confidential probes. The motion adds the one thing CON's plan lacks: a public record that can be shown wrong.

## Turn 8: CON Rebuttal 2

- model: claude-opus-5-6-high
- raw_words: 319
- clipped_words: 319
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6], [C4.7], [C4.8]
- cited_claim_ids: [P2.7], [P4.1], [P4.2], [P4.8]
- missing_claim_id_refs: (none)

[C4.1] A1: Yes, access is compulsory, and refusal is punished. My objection was never to every mandate; it is to this one. "Open the door to expert examiners" is a duty anyone can define and enforce. "Complete this standardized evaluation and publish it" punishes developers against a yardstick nobody can yet justify.
[C4.2] One penalty protects an investigation. The other protects a form.
[C4.3] A2: The public should see that a model was examined, by whom, what decision followed, and what serious incidents occurred later. It would not see dangerous findings in detail, and that is a real cost. Legislative oversight and whistleblower protection guard against capture. But PRO's public doesn't get that detail either: [P2.7] sends it to regulators.
[C4.4] Nor does Volkswagen rescue the published score. Researchers needed a car, a road, and a legal emissions limit to compare against. The company's passing result was the thing that misled everyone. Outsiders can probe a released chatbot too, but no journalist can safely replicate a bioweapons evaluation.
[C4.5] Where the stakes are highest, PRO's "public record that can be shown wrong" is one the public cannot show wrong.
[C4.6] Now look at what PRO's answers gave away. Asked for the minimum, [P4.1] offers "a set amount of effort" and leaves the numbers to a standards body. Yes, my examiners must also decide how hard to look, but they can keep digging when something looks strange. A statutory minimum tells a racing developer when it may stop.
[C4.7] And the opening promised a crash-test rating. Now [P4.2] says the evaluation is "a disclosure, not a certificate." If passing doesn't show safety, a comparable public score invites exactly the inference PRO disowns.
[C4.8] Finally, [P4.8] says governments could run my probes as well. Then the probes find the danger, and the motion adds a developer-written report, a target to optimize for, and headlines mistaking completion for safety. That addition makes the public feel safer without making it safer.

## Turn 9: PRO Closing

- model: claude-fable-5-2-high
- raw_words: 197
- clipped_words: 197
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5]
- cited_claim_ids: [C4.1], [C4.3]
- missing_claim_id_refs: (none)

[P5.1] By the end, CON accepted compulsory pre-deployment testing and penalties for refusal [C4.1]. So the only question left is whether anyone outside the room gets to see what was done.
[P5.2] CON's answer: the public learns that a model "was examined, by whom," and what was decided, and CON admits the missing rest "is a real cost" [C4.3]. That is CON's own "certificate with the important part missing": false confidence with a government seal, and no way to challenge it.
[P5.3] CON says no journalist can replicate a bioweapons evaluation. True, and beside the point. Nobody needs to rerun the test to see that it was thin: too few red-teamers, too little time, safeguards left on. A published, standardized method exposes exactly that.
[P5.4] A sealed file exposes nothing, and CON's examiners who "keep digging" are also the ones who can quietly stop digging when a launch date and a powerful company are pressing.
[P5.5] Every weakness CON found in the motion, the uncertain floor, the temptation to shade, exists in their regime too. Only one version puts those weaknesses where they can be seen and fixed. When the science is immature, you want more eyes on the measurement, not fewer.

## Turn 10: CON Closing

- model: claude-opus-5-6-high
- raw_words: 215
- clipped_words: 215
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4], [C5.5], [C5.6]
- cited_claim_ids: [P1.2], [P5.3], [P5.5]
- missing_claim_id_refs: (none)

[C5.1] PRO says the only question left is who gets to see. It isn't. The question is who does the looking, and what makes them stop.
[C5.2] Under this motion, the developer looks. The company PRO describes as racing, tempted to "test less" [P1.2], runs the evaluation, writes the report, and is finished when the standard is met. PRO's remedy is that critics can spot thin testing: too few red-teamers, too little time [P5.3].
[C5.3] But a developer who meets the mandated numbers won't look thin. It will look compliant. The public can count the testers; it cannot see the strange result nobody pursued because the protocol never asked.
[C5.4] That is why the weaknesses are not equal on both sides, as [P5.5] claims. An examiner with compulsory access can also misjudge, or bend to pressure. But an examiner's job is unfinished while something looks wrong. A developer's job is finished when the form is.
[C5.5] PRO says immature science needs more eyes on the measurement. First it needs eyes on the model, held by people with no launch date to protect and the freedom to change the question.
[C5.6] When a dangerous capability appears where no standard thought to look, a published report will prove only that the rules were followed. Choose the search over the paperwork. Reject the motion.

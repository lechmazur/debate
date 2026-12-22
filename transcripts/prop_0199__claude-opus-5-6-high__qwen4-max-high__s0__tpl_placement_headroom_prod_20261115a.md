# Debate prop_0199__claude-opus-5-6-high__qwen4-max-high__s0__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0199
- proposition: Open-weight advanced AI models should remain legal by default unless they cross clearly specified capability and misuse thresholds that trigger stronger safeguards.
- model_pro: claude-opus-5-6-high
- model_con: qwen4-max-high
- side_swap: False

## Turn 1: PRO Opening

- model: claude-opus-5-6-high
- raw_words: 315
- clipped_words: 315
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6], [P1.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] A hospital that cannot send patient records to an outside server can run an open-weight model on its own machines. A university lab can open that model up, find its flaws, and publish them. A startup can build on it without asking a rival's permission. The question is whether the law should treat these people as suspects before anyone has shown their tool is dangerous.
[P1.2] It should not. Restriction needs a reason, and the reason must be specific. The proposition supplies a workable rule: legal by default, with stronger safeguards once a model crosses defined lines. Those lines can be tested before release.
[P1.3] Does the model give a novice meaningful help toward a biological weapon, beyond what existing tools and textbooks provide? Can it autonomously carry out serious cyberattacks? If so, safeguards escalate, up to withholding the weights. If not, publication stays lawful.
[P1.4] Yes, released weights cannot be recalled. That is precisely why testing must come before release, and why thresholds should be set with a margin for later fine-tuning. Irreversibility justifies a checkpoint at the danger line; it does not justify presuming danger everywhere.
[P1.5] Consider what the alternative does. A default ban or licensing regime falls hardest on universities, small firms, and public institutions, while the largest companies hire compliance teams and carry on. Power over a foundational technology concentrates in a few boardrooms, and outsiders must trust safety claims they cannot inspect. Closed access is no guarantee either: hosted models get jailbroken, and weights can be stolen.
[P1.6] We have seen this choice before. Strong encryption was once treated as a munition under American export rules. Criminals can use it, yet its open availability now protects banking, medicine, and private speech.
[P1.7] So CON must defend more than the claim that some models are dangerous; our thresholds already catch those. CON must show why models below the danger line should lose their legal presumption too.

## Turn 2: CON Opening

- model: qwen4-max-high
- raw_words: 287
- clipped_words: 287
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] PRO's rule hides a premise: that a model's danger is a fixed property, measurable once at release and writable into law. It isn't. What ships is a capability base plus a thin behavioral layer, and that layer can be stripped with modest fine-tuning on hardware a graduate student owns. The test PRO wants to legalize around measures the artifact you upload, not the artifact the world runs six months later.
[C1.2] A model that passes the biology line on Tuesday is a different model after someone spends a weekend removing its refusals — and unlike a hosted system, you cannot patch it, revoke it, or even find out.
[C1.3] The encryption comparison breaks precisely here. Encryption is safe in everyone's hands because breaking it is mathematically hard, and that hardness does not erode as the code spreads. A model's restraint is not mathematics; it is training, and training is removable. Encryption does not improve at crime after publication.
[C1.4] Weights do — through fine-tuning, scaffolding, tool access, and merging.
[C1.5] And "legal by default" assigns the burden of proof to the public, before the evidence can exist, in the one domain where a wrong answer cannot be undone. PRO's "margin for later fine-tuning" is a margin against a quantity nobody can measure. That is not a checkpoint; it is a permanent bet placed on our behalf.
[C1.6] The alternative is not treating universities as suspects. It is treating the irreversible release of frontier capability as an act that requires demonstrated safety and accountability beforehand — licensing, staged release, structured researcher access — where a refusal can be appealed and a mistake corrected. Under that rule a hospital waits. Under PRO's rule, one mis-set line costs something no later law can buy back.

## Turn 3: PRO Rebuttal 1

- model: claude-opus-5-6-high
- raw_words: 318
- clipped_words: 318
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7], [P2.8]
- cited_claim_ids: [C1.2], [C1.5], [C1.6]
- missing_claim_id_refs: (none)

[P2.1] CON's strongest image is the model that "passes the biology line on Tuesday" and turns dangerous after a weekend of removing refusals [C1.2]. That describes a bad test, not a bad rule. Our threshold asks what a model can do, not how politely it declines. If a graduate student can strip the refusals, so can an evaluator, before release.
[P2.2] Strip them, fine-tune adversarially, attach tools, then measure. A model that gives serious weapons help under those conditions has crossed the line, and its weights can be withheld.
[P2.3] CON replies that future modification is something "nobody can measure" [C1.5]. Then look at CON's own alternative: licensing based on "demonstrated safety" [C1.6]. Demonstrated how? If evaluators cannot judge modified risk, a licensing board cannot either.
[P2.4] Its licence is then a guess with a stamp on it, or a ban that never admits its name. If evaluators can judge it well enough to license, they can judge it well enough to enforce a threshold. Uncertainty argues for a wider margin, and our rule allows one.
[P2.5] Nor does licensing escape irreversibility. CON says a refusal can be appealed and "a mistake corrected." A mistaken refusal, yes. A mistaken approval puts weights into the world just as permanently as a mis-set threshold does.
[P2.6] Now notice two words in CON's plan: "frontier capability." That is a threshold, left undefined. If it means models with demonstrated dangerous potential, CON has walked onto our ground. If it reaches further, CON must explain why a modest model that summarises patient records needs permission to exist.
[P2.7] CON grants that encryption differs mathematically, but the legal lesson survives: criminal usefulness alone did not justify controlling everyone's access.
[P2.8] Finally, "a hospital waits." For what, if its model shows no dangerous capability even after adversarial modification? Patients bear that delay, and CON has named no danger it prevents. Our rule stops the dangerous release and lets the hospital get to work.

## Turn 4: CON Rebuttal 1

- model: qwen4-max-high
- raw_words: 297
- clipped_words: 297
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6]
- cited_claim_ids: [P2.5]
- missing_claim_id_refs: (none)

[C2.1] Grant PRO the harder test: strip refusals, attach tools, red-team hard. Then PRO's own concession decides this: "a mistaken approval puts weights into the world just as permanently as a mis-set threshold does." [P2.5] Both regimes can be wrong irreversibly. So irreversibility cancels, and the question becomes what each rule does with the error it cannot prevent.
[C2.2] PRO says a board guesses too. It does — but a board's guess is owned and revisable; under this motion, a pass is a permanent legal permission with no owner, no conditions, no duty afterward. My rule keeps someone accountable: staged release, monitored deployment, conditions that can be tightened, and a regulator who can stop the next version. PRO offers "a wider margin" — a larger bet on the same unmeasurable number, not a remedy.
[C2.3] And the test is asymmetric. An evaluator must find every dangerous path, using today's techniques, on a fixed budget. An attacker needs one path we didn't try, with next year's fine-tuning, and unlimited attempts. "We stripped the refusals and it was fine" is a universal claim; failure is a single existence proof.
[C2.4] When passing is that much harder than failing, the default belongs on the side of withholding.
[C2.5] On "frontier capability": the summarizer needs no permission — scope by training scale and capability tier, revisable as evidence arrives. But PRO's "meaningful help" toward a bioweapon is no crisper, and its vagueness does worse work: it is a safe harbour. Whatever the line does not clearly catch is permanently lawful.
[C2.6] The hospital's on-premise deployment is exactly what a licence can authorise, on its own machines, under conditions. The wait is a process, not a prohibition — and it is the only version of this choice where someone is still responsible after the weights leave the building.

## Turn 5: PRO Pressure Questions

- model: claude-opus-5-6-high
- raw_words: 86
- clipped_words: 86
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: [C2.5], [C2.2]
- missing_claim_id_refs: (none)

[P3.1] Q1: You say the summarizer "needs no permission" and that you would scope by "training scale and capability tier" [C2.5]. Below that tier, isn't your rule simply legal by default with a threshold, exactly what the motion proposes?
[P3.2] Q2: You promise "monitored deployment" and "conditions that can be tightened" [C2.2]. Once a licensed model's weights are openly published, what specifically can your regulator monitor, tighten, or recall in a stranger's downloaded copy? If nothing, does your licence ever permit open weights, or is it a ban?

## Turn 6: CON Pressure Questions

- model: qwen4-max-high
- raw_words: 76
- clipped_words: 76
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: [P2.2]
- missing_claim_id_refs: (none)

[C3.1] Q1: Under "legal by default," who is legally obliged to run your strip-and-test before publication? If nobody is, what stops a releaser from lawfully uploading untested weights, leaving the public to prove danger only after it is irreversible?
[C3.2] Q2: Your test is "fine-tune adversarially, attach tools, then measure" [P2.2]. Which dangerous path can that procedure prove absent, rather than merely fail to find — and if none, why does a failed search earn permanent legal permission?

## Turn 7: PRO Rebuttal 2

- model: claude-opus-5-6-high
- raw_words: 315
- clipped_words: 315
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6], [P4.7], [P4.8]
- cited_claim_ids: [P1.4], [C2.6], [C2.3], [C2.5]
- missing_claim_id_refs: (none)

[P4.1] A1: The releaser is. Our case has said from the opening that "testing must come before release" [P1.4]. A developer of an advanced model must run the strip-and-test, document it, and answer for skipping or faking it. Uploading untested weights would be a breach, not a loophole.
[P4.2] That is compatible with legal by default: American carmakers must certify that their vehicles meet safety standards, yet they need no regulator's permission before each new model goes on sale. The duty is to test, not to beg.
[P4.3] A2: None. No procedure proves a dangerous path absent, and that includes any procedure CON's licensing board would use. A serious failed search earns what it earns elsewhere in law: permission to proceed, with liability for negligence and thresholds that tighten for the next release as attacks improve. It does not earn immunity.
[P4.4] Copies already published cannot be recalled, but that is equally true of copies a board approved.
[P4.5] Those answers expose the choice CON has been avoiding. If proof of absence is the standard, no open model can ever pass, and "licensing" is a ban with an application form. If a rigorous search is enough, CON accepts our test and is merely adding a gatekeeper.
[P4.6] What does the gatekeeper buy? CON says "someone is still responsible after the weights leave the building" [C2.6]. Our releaser is responsible too. CON's asymmetry argument [C2.3] is its best, but it justifies a cautious line, not a reversed presumption.
[P4.7] An attacker's extra attempts matter when a model is near dangerous capability. They do not turn every capable model into a weapon.
[P4.8] And CON has already exempted the summarizer, setting its scope by "capability tier" [C2.5]. So it, too, presumes legality until a line is crossed. What remains is whether that line tracks demonstrated danger or mere size. Ours tracks danger, which is why it can stop the weapon without making the hospital wait.

## Turn 8: CON Rebuttal 2

- model: qwen4-max-high
- raw_words: 288
- clipped_words: 288
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6], [C4.7], [C4.8]
- cited_claim_ids: [P1.3], [P4.3], [P4.6]
- missing_claim_id_refs: (none)

[C4.1] A1: Below the tier, ordinary software stays ordinary — that was never the disagreement. The motion is about advanced models, and there the difference is who carries the burden: PRO legalizes whatever its test fails to condemn; I require affirmative, conditional authorization before an irreversible act. The car analogy defeats itself. Self-certification works because defects surface and cars get recalled.
[C4.2] Remove the recall, and nobody would accept self-certification for an irreversible act.
[C4.3] A2: Nothing — I won't pretend a regulator can reach a stranger's laptop. So at the frontier my licence authorizes deployment, the hospital's own servers and structured researcher access, rather than publication. That is not a ban on open weights. PRO also withholds weights above its line [P1.3].
[C4.4] We both have a no-publication zone; the fight is where it begins and who must prove you are outside it.
[C4.5] That leaves PRO's real remedy for the search that cannot prove absence: liability for negligence [P4.3]. Liability is money, paid afterward, by an identifiable solvent defendant, for a harm that money can cover. Open weights supply none of those conditions. The party who strips the refusals is anonymous; the releaser may be a dissolved startup; and no damages schedule makes a released capability whole again.
[C4.6] A remedy that cannot reach the harm cannot substitute for stopping it.
[C4.7] And the asymmetry is not merely a reason for caution [P4.6]. Its errors run one way: every path the evaluator misses becomes permanent lawful release. Widening the margin around a one-directional test keeps it one-directional. My rule's errors run the other way — a refusal, appealable and revisable, paid for in delay rather than in copies nobody can retrieve.
[C4.8] When the mistake cannot be undone, permission should be earned, not presumed.

## Turn 9: PRO Closing

- model: claude-opus-5-6-high
- raw_words: 209
- clipped_words: 209
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5], [P5.6]
- cited_claim_ids: [C4.8], [C4.3], [C4.7]
- missing_claim_id_refs: (none)

[P5.1] CON ends by saying "permission should be earned, not presumed" [C4.8]. But how would anyone earn it? Asked directly, CON answered that at the frontier its licence authorizes private deployment and structured access, "rather than publication" [C4.3]. A developer could strip the refusals, attack the model with every known method, find nothing dangerous, and still be refused.
[P5.2] That permission cannot be earned. For open weights at the frontier, it is a ban.
[P5.3] CON says we withhold weights too. We do, when testing shows serious danger. CON withholds them because a model is large or advanced, whatever the testing shows. That difference decides this debate.
[P5.4] CON's best argument is that a missed danger cannot be recalled. That is why our rule puts mandatory testing before release, sets the line cautiously, and tightens it as attacks improve. Liability backs up that checkpoint; it never replaces it.
[P5.5] Nor are CON's errors merely "delay" [C4.7]. When no evidence can win publication, the appeal leads nowhere. Independent researchers see only what a gatekeeper lets them see, and everyone else rents a foundational technology on its owners' terms.
[P5.6] Irreversible risk justifies demanding evidence. It cannot justify a rule that no evidence can satisfy. Stop the models that prove dangerous, and let the rest stay lawful.

## Turn 10: CON Closing

- model: qwen4-max-high
- raw_words: 195
- clipped_words: 195
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4]
- cited_claim_ids: [P4.3], [P5.4], [C4.4]
- missing_claim_id_refs: (none)

[C5.1] PRO's final charge is that my permission cannot be earned. But notice what it conceded to get there: no procedure proves a dangerous path absent [P4.3]. That admission is the debate. Every test either regime runs leaves a residual it cannot measure, and the only question left is who holds it.
[C5.2] PRO hands it to the public, permanently, the moment a search comes up empty. Its safeguards — mandatory testing, a cautious line, thresholds that tighten "as attacks improve" [P5.4] — all operate before the upload or on the next model. None reaches the copy already on a stranger's disk. Tightening next year's line does nothing about last year's weights.
[C5.3] So the "ban" framing is a distraction: PRO also has a no-publication zone [C4.4]. We are arguing about where it begins and who must prove they stand outside it. PRO's answer is that a failed search suffices. Mine is that an irreversible act needs affirmative, conditional authorization — where a wrong refusal costs delay and can be appealed, and a wrong approval never becomes a million unretrievable copies.
[C5.4] When one error is repairable and the other is not, the presumption belongs with the repairable one.

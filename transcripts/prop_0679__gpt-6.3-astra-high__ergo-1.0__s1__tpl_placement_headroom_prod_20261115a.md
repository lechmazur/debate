# Debate prop_0679__gpt-6.3-astra-high__ergo-1.0__s1__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0679
- proposition: AI-generated evidence (summaries, translations, reconstructions) should be presumptively inadmissible in criminal trials unless independently verified by a human expert.
- model_pro: gpt-6.3-astra-high
- model_con: ergo-1.0
- side_swap: True

## Turn 1: PRO Opening

- model: gpt-6.3-astra-high
- raw_words: 289
- clipped_words: 289
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] A witness gives a recorded statement in a language the jurors don’t speak. She says, “It could have been him.” The AI translation reads, “It was him.” Play the recording ten times. How are those jurors supposed to discover that the only positive identification came from the software?
[P1.2] The party offering AI-generated evidence should bear the burden of establishing its fidelity. Presume it inadmissible until a human expert independently checks the particular output against the underlying evidence and can defend that judgment under questioning.
[P1.3] An interpreter checks whether the translation preserves uncertainty. A forensic accountant reviewing an AI summary of bank records looks for omitted reversals as well as invented transactions. A reconstruction specialist distinguishes positions established by measurements from movements the model filled in. Where several paths fit the evidence, the expert can verify a depicted route as one possibility, not as the route actually taken.
[P1.4] General accuracy testing cannot tell us whether this is the case where the model dropped a qualifier. And telling jurors to give the translation less weight leaves them guessing whether to discount a confident identification slightly or discard it altogether. They need to know what the witness actually said.
[P1.5] The real dispute is who pays to find out. If courts wait for a specific objection, defense counsel may need to hire a translator just to discover grounds for challenging the prosecution’s exhibit. That makes accuracy depend on the resources of the party that never chose to use the tool.
[P1.6] Verification costs time and money. Both sides remain free to use AI to search records, prepare questions and locate original evidence. The price of putting the machine’s version before a criminal jury should be finding someone qualified to take responsibility for its accuracy.

## Turn 2: CON Opening

- model: ergo-1.0
- raw_words: 299
- clipped_words: 299
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6], [C1.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] PRO’s translation example proves too much. If software turns “could have been him” into “It was him,” the problem is a false identification without foundation, not the absence of a particular ritual called expert verification. A bilingual witness can expose the error; an expert can still miss it. The relevant question is whether this output is reliable enough for this purpose, under ordinary rules governing authentication, hearsay, expert evidence, and unfair prejudice.
[C1.2] The motion replaces that inquiry with a blanket expert prerequisite. It sweeps together a checkable translation, a summary linked line-by-line to disclosed bank records, and a speculative reconstruction, although their risks differ radically. It also sweeps together prosecution and defense. An indigent defendant with an accurate, exculpatory AI translation could be barred because no independent expert is available, while a wealthy party hires one to launder questionable output with a credential.
[C1.3] That is not a safeguard against unreliable evidence; it is a safeguard for parties who can afford the approved safeguard.
[C1.4] Nor does “human expert” guarantee independence or fidelity. Experts select source material, interpret ambiguous passages, and make mistakes; requiring one may simply add an expensive rubber stamp. Meanwhile, transparent comparison with originals, disclosed inputs, reproducibility testing, and cross-examination can reveal precisely the omitted qualifier or invented transaction PRO describes. Where those checks fail, exclusion is justified.
[C1.5] Where they succeed, mandatory expert verification adds delay without adding truth.
[C1.6] Finally, the presumption confuses admissibility with weight. Jurors assess evidence whose production they do not understand, assisted by foundation requirements and adversarial challenge. If an AI output is so opaque that its accuracy cannot be tested, it should fail for that reason. But reliability is not established by humanity alone.
[C1.7] The motion fails because it excludes trustworthy evidence, privileges resources over reliability, and mistakes a fallible checkpoint for proof.

## Turn 3: PRO Rebuttal 1

- model: gpt-6.3-astra-high
- raw_words: 280
- clipped_words: 280
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7], [P2.8]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P2.1] Take CON’s bank summary, linked line by line to disclosed records. Follow every link. Every listed deposit appears exactly as reported. Yet the summary overstates the defendant’s income because it omits a reversal.
[P2.2] Which link takes you to the missing line?
[P2.3] Checking the summary against the records catches inventions. Checking the records against the summary catches omissions. Disclosure makes that second check possible. Our presumption requires someone qualified to perform it before jurors see the total.
[P2.4] CON would let a judge rely on how easily an error could be found without requiring anyone to look.
[P2.5] CON’s bilingual witness illustrates how modest that requirement can be. If she has the expertise to interpret the dialect, independently checks the recording and can explain her reading, she can verify the translation. No particular credential or outside hire is required. Conversely, a paid expert who merely signs off hasn’t independently verified anything.
[P2.6] The judge can still exclude a speculative reconstruction after genuine review. Verification is a floor, not a ticket to admission.
[P2.7] CON’s hardest case is the indigent defendant who cannot secure review of an exculpatory translation. But notice who gets to know that translation is “accurate”: CON, by stipulation. A judge who doesn’t speak the language learns little from replaying the recording, and rerunning the software may simply reproduce the error.
[P2.8] That defendant deserves publicly funded language assistance. Relaxing the rule instead leaves defendants needing that same scarce expertise to uncover errors in prosecution exhibits. And while defendants can choose whether to offer an AI translation, they cannot choose how many unverified exhibits the state offers against them. Put the cost of checking each exhibit on the party that chooses to use it.

## Turn 4: CON Rebuttal 1

- model: ergo-1.0
- raw_words: 296
- clipped_words: 296
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C2.1] PRO’s missing reversal does not rescue the motion; it exposes its overbreadth. An omitted line is found by reconciling the summary against the complete records, not by uttering the words “human expert.” If comparison is manageable, disclosure and adversarial testing can expose the omission. If the records are too voluminous or technical, the judge may require a qualified reviewer. That supports tailored foundation requirements, not a universal expert prerequisite for every AI translation, summary, and reconstruction.
[C2.2] PRO also changes the comparison. CON does not choose “no check”; I allow exclusion whenever reliability cannot be established. The question is whether independent expert review is the only permissible check. It plainly is not: an expert can miss a reversal or rubber-stamp the output, while disclosed inputs and reproducible comparisons can sometimes establish fidelity without one.
[C2.3] Making fallible review mandatory does not guarantee completeness; it guarantees an additional gatekeeper.
[C2.4] Their answer on indigency is an aspiration, not a safeguard. I do not stipulate accuracy; I object to excluding potentially reliable evidence without finding it unreliable. Publicly funded language assistance may be desirable, but until it exists, the presumption still excludes an exculpatory translation that no expert is available to approve. Nor does “the defendant can choose not to offer it” answer the loss: the rule removes an affordable way to present a defense while leaving the state better positioned to purchase compliance.
[C2.5] Putting costs on the offeror does not equalize resources; it advantages the party with more of them.
[C2.6] PRO has proved that omissions matter. They have not proved that expert review is the only way to find them, or that exclusion pending such review tracks truth. A rule that bars demonstrably faithful evidence because the approved reviewer is unavailable is not a floor; it is an access barrier.

## Turn 5: PRO Pressure Questions

- model: gpt-6.3-astra-high
- raw_words: 65
- clipped_words: 65
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P3.1] Q1: When reconciliation is “manageable,” must the prosecution show it actually reconciled its AI summary against the complete records before admission, or is it enough that the defense could do so?
[P3.2] Q2: You object to excluding “potentially reliable” evidence but allow exclusion when reliability cannot be established. If no qualified speaker has checked the recording, what establishes that the exculpatory translation preserved the witness’s meaning?

## Turn 6: CON Pressure Questions

- model: ergo-1.0
- raw_words: 74
- clipped_words: 74
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C3.1] Q1: You allow a bilingual witness to verify a translation. If disclosed recordings and reproducible comparisons let the judge test fidelity, why is that not verification, and what does “expert” add beyond a case-specific reliability finding?
[C3.2] Q2: If no qualified reviewer is available, must an indigent defendant’s exculpatory translation be excluded even when fidelity is otherwise established? If yes, what reliability interest is served; if no, what exception are you adding to the motion?

## Turn 7: PRO Rebuttal 2

- model: gpt-6.3-astra-high
- raw_words: 282
- clipped_words: 282
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P4.1] A1: It is verification if someone with the requisite language expertise actually compares the recording with the translation. A judge’s ability to reproduce the software’s answer isn’t the ability to interpret the recording. Even a fluent judge should hear the decisive linguistic judgment from someone both sides can question. “Expert” requires competence in the task; “independently verified” requires exercising it on this exhibit.
[P4.2] A2: Yes. Without a qualified human reviewer, exclude the AI translation, even for an indigent defendant. If fidelity is certain by hypothesis, exclusion buys no accuracy in that instance. The reliability interest is giving real courts a way to distinguish that case from its convincing counterfeit before the verdict.
[P4.3] Take a strong version of CON’s alternative. Two translation systems agree, the recording is disclosed, and another witness confirms that the speaker described spending evenings with the defendant. Can the judge now tell whether she said “he was with me that evening” or “he was usually with me in the evenings”? Every surrounding detail could check out while the alibi disappears.
[P4.4] If those checks suffice, the prosecution can use them to turn a tentative identification into a positive one, leaving an indigent defendant to find the very expert CON says is unavailable. If they don’t suffice, CON’s rule also keeps the alibi translation out. Where is the promised access advantage?
[P4.5] For the simple bank summary, the burden of verification shrinks with the task. A bookkeeper who understands how the ledger records reversals can reconcile it and explain the result. CON would spare the prosecution even that modest effort. Before accepting that bargain, ask who has to comb through the ledger when the prosecution’s total looks plausible enough to pass unchallenged.

## Turn 8: CON Rebuttal 2

- model: ergo-1.0
- raw_words: 293
- clipped_words: 293
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C4.1] A1: The prosecution must actually establish the foundation; it is not enough that the defense could reconcile the summary. If reconciliation is the chosen method, someone competent must perform it, and the defense must receive enough disclosure to test it. But that person need not be an additional, independent expert in every case. A witness who understands the ledger can reconcile the complete records and be cross-examined, with expert review required when the task genuinely demands it.
[C4.2] A2: If no reliable evidence establishes that the translation preserved the witness’s meaning, it should be excluded. But “no independent expert” is not synonymous with “no reliable evidence.” A qualified bilingual witness who is not independent of the parties may supply that foundation, with corroboration reinforcing it; if no adequate foundation exists, CON excludes the output. The disagreement is over a mandatory gatekeeper, not over whether unchecked translations deserve admission.
[C4.3] That distinction decides the debate. PRO expressly concedes that an exculpatory translation must be excluded even when fidelity is certain, solely because no qualified reviewer is available. Exclusion then buys no accuracy in that case, while potentially disabling an indigent defense. CON preserves the reliability inquiry without imposing that empty cost.
[C4.4] PRO’s alibi hypothetical presents a false choice. Agreement between systems and corroborating witnesses may still leave the decisive tense unresolved; then CON’s foundation fails. But where other evidence does resolve fidelity, PRO still excludes it. That is the access advantage CON promises: reliable defense evidence is not rejected merely because the approved reviewer is unavailable.
[C4.5] The same answer defeats the bank-ledger example. Actual reconciliation is required when necessary, not merely possible; an unnecessary second credential is not. PRO has shown why courts must test reliability, not why only one fallible human checkpoint can do so.

## Turn 9: PRO Closing

- model: gpt-6.3-astra-high
- raw_words: 192
- clipped_words: 192
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P5.1] Listen to whom CON trusts to establish what the witness said: a “qualified bilingual witness who is not independent of the parties.” That witness can do exactly what the motion requires. “Independently” describes how the human verifies the translation. A defense witness can listen to the recording, interpret it herself, and explain under questioning whether the software got the crucial phrase right. No second hire. No second credential.
[P5.2] So where does CON actually save an indigent defendant the cost of verification? Only where no qualified person has made that comparison. Here CON promises admission “where other evidence does resolve fidelity.” But what does corroboration establish?
[P5.3] Suppose other evidence proves beyond dispute that the defendant was with her that evening. That proves the alibi. It still doesn’t prove she said so. Admit the corroborating evidence on its own merits.
[P5.4] Why count the recording as independent confirmation?
[P5.5] That distinction matters just as much when the prosecution claims a second witness identified the defendant. Before jurors count that second voice against him, the prosecution should have to show, through someone who understands the recording and independently checked it, that the identification came from the witness.

## Turn 10: CON Closing

- model: ergo-1.0
- raw_words: 191
- clipped_words: 191
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C5.1] The decisive concession is that PRO excludes an exculpatory translation even when fidelity is certain, solely because no approved reviewer is available. Then the rule no longer protects jurors from machine error. It excludes truthful defense evidence while purchasing no accuracy.
[C5.2] The closing tries to escape by calling any qualified bilingual witness a verifying expert. But that concedes the central point: reliability comes from a competent person actually checking this output, not from an additional credential or second hire. Once that is the test, the mandatory category does no independent work. Courts can require task-specific comparison when needed, hear it tested through questioning, and exclude the exhibit when no adequate foundation exists.
[C5.3] Nor does corroboration prove the words on a recording. CON never claimed it does. The distinction is evidence that fails to establish fidelity, which should be excluded, versus evidence that establishes fidelity without the motion’s preferred gatekeeper, which PRO still excludes.
[C5.4] Criminal evidence rules should allocate the burden of proving reliability, not impose exclusion after reliability has been proved. A safeguard adding no truth in the conceded case, while disabling an indigent defense, cannot justify the proposition as written.

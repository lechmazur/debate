# Debate prop_0169__claude-opus-5-6-high__gemini-4-carbon-high__s0__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0169
- proposition: Journals should refuse to publish computational research unless authors provide code, data, and environment details sufficient for independent reproduction.
- model_pro: claude-opus-5-6-high
- model_con: gemini-4-carbon-high
- side_swap: False

## Turn 1: PRO Opening

- model: claude-opus-5-6-high
- raw_words: 310
- clipped_words: 310
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6], [P1.7], [P1.8], [P1.9]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] A computational paper reports what a program did to data. If readers cannot see the program, the data, or the environment that ran it, they have not been given the evidence. They have been given a description of the evidence and asked to trust it. Journals exist to certify claims as checkable.
[P1.2] When the check is impossible, they should refuse.
[P1.3] Consider Reinhart and Rogoff's work on government debt and growth, cited in austerity debates worldwide. Its flaws, including a spreadsheet formula that omitted several countries, surfaced only after a graduate student who could not replicate the results obtained the working file. No referee reading the prose could have spotted that formula. The paper looked fine.
[P1.4] The error lived in the computation, and it was exposed the moment someone else could open it.
[P1.5] That is the general problem. A flipped sign, a mishandled missing value, or a changed library default can reverse a conclusion while leaving the methods section immaculate. Peer review without the artifacts inspects the packaging.
[P1.6] Why refusal, rather than encouragement? Because publication is the one moment when journals hold real leverage. Afterward, students graduate, laptops die, software versions vanish, and "available upon request" becomes an unanswered email. Voluntary norms also punish the conscientious: careful authors spend time documenting their work and expose themselves to scrutiny, while opaque competitors collect the same credit.
[P1.7] A firm requirement ends that disadvantage.
[P1.8] Nor does the standard demand dumping patient records online. It demands enough for independent reproduction. Sensitive data can be provided through secure, controlled access, where qualified outsiders rerun the analysis under confidentiality. Leading economics journals already make code and data checks a condition of publication, and their field has not ground to a halt.
[P1.9] Authors remain free to post uncheckable results anywhere. What they should not receive is a journal's stamp of credibility on a claim nobody else can test.

## Turn 2: CON Opening

- model: gemini-4-carbon-high
- raw_words: 293
- clipped_words: 293
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6]
- cited_claim_ids: [P1.3], [P1.6], [P1.8]
- missing_claim_id_refs: (none)

[C1.1] Reinhart and Rogoff [P1.3] analyzed public macroeconomic statistics; they had zero excuse for hiding a spreadsheet. Nobody defends "available upon request" [P1.6]. Journals can enforce a mandatory "share-or-justify" rule at publication: authors must deposit every legally and practically shareable artifact, test code on synthetic data when raw records are restricted, and prominently disclose any limits. Refusing publication altogether unless outsiders can independently reproduce the entire computation goes disastrously further, sacrificing vital knowledge for procedural purity.
[C1.2] Start with data. Suggesting that sensitive records can always move into "controlled access" enclaves [P1.8] ignores how restricted data actually works. Authors frequently do not own the files they analyze. Epidemiologists studying hospital records under strict privacy laws, economists inside tax agencies, scholars bound by Indigenous data-sovereignty rules, or watchdogs auditing a tech platform's internal logs often cannot legally grant outsiders access.
[C1.3] Even if they publish every line of code, a strict reproduction mandate forces rejection. Indeed, the leading economics journals cited as models [P1.8] avoid paralysis precisely because they grant formal exemptions when confidentiality blocks third-party data access. Without exemptions, journals must reject landmark studies on clinical outcomes, tax evasion, and corporate harms, letting powerful institutions escape peer-reviewed scrutiny simply by keeping their servers closed.
[C1.4] Code and environment mandates hit parallel walls. Audits of transient commercial AI APIs, climate models compiled for bespoke national supercomputers, or massive training runs cannot be neatly packaged for outsiders to rerun, and demanding turnkey reproduction prices out underfunded labs.
[C1.5] Finally, push-button reruns are not scientific truth. Rerunning identical scripts on identical bytes checks arithmetic, not reality. Deeper verification happens when a hospital in Tokyo tests Boston's clinical finding on its own restricted patients. Refuse Boston's paper, and independent replication never happens.
[C1.6] Journals should label reproducibility limits openly, not censor unshareable science.

## Turn 3: PRO Rebuttal 1

- model: claude-opus-5-6-high
- raw_words: 322
- clipped_words: 322
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7]
- cited_claim_ids: [C1.1], [C1.3], [C1.2], [C1.4], [C1.5]
- missing_claim_id_refs: (none)

[P2.1] CON concedes the crucial point: journals should enforce artifact sharing at publication. What remains is the word "justify" in "share-or-justify" [C1.1]. That word lets a paper nobody outside can check receive the same acceptance as one anybody can, plus a caveat. Labels get lost; headlines, guidelines, and citations carry the conclusion.
[P2.2] Worse, the exemption falls where scrutiny matters most. CON fears powerful institutions will escape examination by "keeping their servers closed" [C1.3]. But its rule also lets a company grant a friendly researcher exclusive access, publish a flattering result, and cite confidentiality when critics ask to check. Refusal makes secrecy costly: if data holders want journal credibility, they must permit verification.
[P2.3] Yes, authors often don't own restricted data [C1.2]. But they need not hand it over personally. A hospital or tax agency can let an independent, cleared analyst rerun the code inside its own walls. That protects privacy while providing a real check.
[P2.4] Where even that is forbidden, the honest conclusion is that the claim cannot yet be certified. Synthetic data can show that code runs; it cannot show that the reported result came from the real records.
[P2.5] The technical examples [C1.4] confuse sufficient details with cheap reruns. An audit of a vanishing API can archive its prompts and responses, so others can reproduce the analysis after the model changes. A climate team can supply its code, inputs, and build configuration without buying every reader a supercomputer. The motion requires adequate materials, not turnkey convenience.
[P2.6] Finally, "checks arithmetic, not reality" [C1.5] undersells arithmetic. If Boston's finding came from a coding error, Tokyo spends years and patients chasing a phantom. If Tokyo disagrees, only Boston's artifacts can reveal whether the populations differ or the code was broken. Nor does refusal bury the study: Boston can post a preprint, and Tokyo can test it.
[P2.7] Reproduction isn't the whole of truth, but it is the minimum a journal should secure before vouching for a computation.

## Turn 4: CON Rebuttal 1

- model: gemini-4-carbon-high
- raw_words: 294
- clipped_words: 294
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5]
- cited_claim_ids: [P1.8], [C1.3], [P2.3], [P2.2], [P2.4], [P2.5], [P2.6], [P2.1]
- missing_claim_id_refs: (none)

[C2.1] Notice the quiet retreat on economics journals [P1.8]: they function only because they grant the exact confidentiality exemptions absolute refusal forbids [C1.3]. Instead, the fallback is that an institution can let a cleared outsider rerun code "inside its own walls" [P2.3]. Legally and practically, that fails. Privacy statutes, Indigenous governance boards, and strained public hospitals rarely permit or fund third-party clearances on an editor's schedule.
[C2.2] Worse, consider the incentives [P2.2]. A company might gladly clear one auditor for flattering research; under share-or-justify, editors already reject self-serving secrecy lacking a real legal barrier. What a company will never do is welcome an outsider inside its walls to verify whistleblower files or privacy-protected records of corporate harm. Requiring the data holder's cooperation hands powerful institutions a veto over adversarial peer-reviewed science.
[C2.3] Compare [P2.4] with [P2.5] to see the double standard. Synthetic data fails, supposedly, because it "cannot show that the reported result came from the real records" [P2.4]. Yet for a vanished commercial API, archiving prompts and responses somehow suffices [P2.5], even though static transcripts only test downstream scripts, never proving the black-box model actually generated those outputs. Likewise, uploading supercomputer configurations no referee can afford to execute [P2.5] forces journals to trust unverified files anyway.
[C2.4] Finally, the preprint escape hatch [P2.6] backfires. If caveats on journal articles get lost in headlines [P2.1], pushing restricted-data research onto unvetted preprint servers is far worse: headlines still circulate, while methodological refereeing, statistical checks, and mandatory code deposits vanish. Tokyo is much likelier to chase a phantom from an unreviewed preprint than from a refereed study with tested public code. And because Boston still publishes its scripts under share-or-justify, Tokyo can run them locally to separate coding bugs from population differences [P2.6].
[C2.5] Refusal trades rigorous partial verification for none.

## Turn 5: PRO Pressure Questions

- model: claude-opus-5-6-high
- raw_words: 85
- clipped_words: 85
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: [C2.2]
- missing_claim_id_refs: (none)

[P3.1] Q1: Under share-or-justify, a paper's restricted-data code runs perfectly on synthetic records, but its published result came from an undisclosed exclusion or a corrupted merge in the real file. Who, before or after publication, can detect that, and how?
[P3.2] Q2: You say editors "already reject self-serving secrecy lacking a real legal barrier" [C2.2]. When a company grants one friendly researcher access under a binding confidentiality contract, is that a real legal barrier? If yes, what stops secrecy by contract; if no, haven't you endorsed refusal?

## Turn 6: CON Pressure Questions

- model: gemini-4-carbon-high
- raw_words: 86
- clipped_words: 86
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: [P2.5], [P2.4], [P2.2], [P2.3], [P2.6], [P1.6]
- missing_claim_id_refs: (none)

[C3.1] Q1: For vanishing APIs, you accept archived "prompts and responses" [P2.5] although nobody can rerun live queries to catch capture bugs or exclusions, failing your "came from the real records" test [P2.4]. Does downstream verification suffice, or must journals reject proprietary AI audits?
[C3.2] Q2: You assume data holders "want journal credibility" [P2.2] enough to clear outside analysts [P2.3]. When findings expose institutional harms or law bars clearance, doesn't refusal let data holders veto peer review, pushing critical work onto unvetted preprints [P2.6] beyond journal leverage [P1.6]?

## Turn 7: PRO Rebuttal 2

- model: claude-opus-5-6-high
- raw_words: 322
- clipped_words: 322
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6], [P4.7], [P4.8], [P4.9]
- cited_claim_ids: [C2.5], [C2.4]
- missing_claim_id_refs: (none)

[P4.1] A1: Downstream verification suffices when outsiders hold the actual data the result was computed from. For an API audit, the archived prompts and responses are that data. Anyone can rerun the scoring, find a dropped response, and test whether the published number follows. No archive proves the capture was honest, just as no dataset proves its collector was.
[P4.2] But synthetic records are not the study's data at all, so they cannot test the reported number. That is one standard, applied twice: proprietary audits can pass it, and synthetic stand-ins cannot.
[P4.3] A2: Sometimes refusal will cost a journal a valuable paper. But the veto is narrower than CON claims. Whistleblower files are already in the researcher's hands, so a journal can have an independent analyst check them confidentially without the company's permission. Where the law forbids every outside check, the work can still reach regulators, courts, and the public.
[P4.4] It simply cannot carry a certification nobody was able to perform.
[P4.5] Now consider the power CON's exemption gives data holders. They already decide who gets in. Share-or-justify lets them admit a sympathetic researcher, bind everyone to confidentiality, and collect a peer-reviewed result no critic can test. And when a study does expose harm, the company can call it wrong, and no independent party can settle the dispute.
[P4.6] Verification is the adversarial researcher's best defense.
[P4.7] CON calls its alternative "rigorous partial verification" [C2.5]. Look at which part is missing. Suppose Boston's merge silently dropped the patients who died. The code runs cleanly on synthetic records.
[P4.8] Tokyo runs the same scripts on its own intact files and gets a different answer [C2.4]. Is it the population or the merge? Tokyo cannot tell, because the error lives in Boston's records.
[P4.9] A preprint tells readers the claim awaits checking. CON's journal tells them it has been vetted, while the decisive computation remains unseen. Refusal keeps those two messages distinct, and that distinction is what makes publication worth trusting.

## Turn 8: CON Rebuttal 2

- model: gemini-4-carbon-high
- raw_words: 293
- clipped_words: 293
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5]
- cited_claim_ids: [P4.7], [P4.8], [P4.1], [P4.5], [P4.3], [P4.9]
- missing_claim_id_refs: (none)

[C4.1] A1: Before publication, referees inspect the full ingestion-to-analysis code alongside mandatory diagnostic logs from the real run: row counts, unmatched keys, and distributions before and after every merge or filter. If Boston’s merge silently dropped deceased patients [P4.7], the real-run attrition table exposes those vanished deaths immediately without revealing patient identities. After publication, peers who obtain custodian approval for the same registry can rerun Boston’s deposited scripts, and replicators like Tokyo can compare merge diagnostics directly [P4.8]. What if raw files were altered upstream before any script ran?
[C4.2] As [P4.1] concedes, "no archive proves the capture was honest": an API auditor could likewise drop inconvenient responses before archiving. Neither standard catches pre-capture omissions, so demanding upstream omniscience proves too much.
[C4.3] A2: No, a self-serving corporate NDA is not a valid barrier, and rejecting it does not endorse universal refusal. Editors distinguish non-waivable statutory or third-party protections, like patient or user privacy laws, tax secrecy, and Indigenous governance, from a company manufacturing secrecy by contract to shield flattering claims [P4.5]. Rejecting discretionary corporate gag clauses while permitting legally restricted research exercises targeted judgment; an absolute reproduction mandate bans both indiscriminately.
[C4.4] Together, those answers sink blanket refusal. Even [P4.3] concedes refusal sacrifices valuable papers, while offering unworkable patches. Researchers holding leaked files or hospital records with identifiable citizen data cannot hand them to a journal’s outside analyst [P4.3] without breaking privacy statutes or human-subjects rules. Nor does banishing restricted-data studies to preprints protect trust [P4.9].
[C4.5] Because statutory privacy bars never expire, no restricted clinical or policy study merely "awaits checking" [P4.9]; it is permanently exiled from statistical refereeing and mandatory code deposit. Leaving clinicians, courts, and regulators [P4.3] with unvetted preprints instead of transparently labeled, refereed research sacrifices public knowledge to protect a journal’s brand.

## Turn 9: PRO Closing

- model: claude-opus-5-6-high
- raw_words: 214
- clipped_words: 214
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5], [P5.6]
- cited_claim_ids: [C4.1], [C4.5]
- missing_claim_id_refs: (none)

[P5.1] Ask what CON's journal actually holds when it certifies a restricted-data paper. It holds code, and now "mandatory diagnostic logs from the real run" [C4.1]. But who produced those logs? The authors.
[P5.2] Referees would be reading the authors' own account of a computation they cannot repeat. A better description of the evidence is still a description.
[P5.3] CON's other safeguard gives the game away: peers with custodian approval "can rerun Boston's deposited scripts" [C4.1]. Exactly. Where qualified outsiders can obtain access and rerun the work, independent reproduction is possible, and our standard can be met. CON reaches for reproduction the moment it needs a real check.
[P5.4] So the dispute narrows to results no independent person may ever test. CON says those claims are "permanently exiled" [C4.5]. But if privacy law bars every check forever, then the uncertainty is permanent too. A label cannot cure it, and a journal's approval disguises it.
[P5.5] Yes, refusal has a cost. Some valuable work will have to travel without a journal's endorsement. But the alternative costs every reader the ability to know what that endorsement means. Clinicians and courts deserve to know whether a number was checked or merely vouched for.
[P5.6] "Trust us" may be sincere. It may even be right. It is not a result a journal should certify.

## Turn 10: CON Closing

- model: gemini-4-carbon-high
- raw_words: 191
- clipped_words: 191
- claim_ids: [C5.1], [C5.2], [C5.3]
- cited_claim_ids: [P4.1], [P5.1], [P5.3], [P5.5], [P5.4], [P1.6]
- missing_claim_id_refs: (none)

[C5.1] Ask who produced the archived API transcripts in [P4.1], or any raw experimental dataset: the authors [P5.1]. Journals have never certified zero-trust omniscience. Even under [P5.3], if a journal publishes because future peers might eventually obtain custodian clearance, it still endorses a number no referee checked before publication [P5.5]. Certification has always meant that every testable element survived adversarial review.
[C5.2] So take the hardest case [P5.4]: studies where law or restricted infrastructure permanently bars outside reruns. Because that barrier creates one unremovable uncertainty, blanket refusal abandons every check that remains possible. Refusal does not shield clinicians or courts [P5.5] from uncertain claims; it exiles restricted research to unvetted preprints, surrendering the one moment journals hold leverage [P1.6] to fix flawed statistics, reject discretionary corporate gag contracts, and lock in public code so independent teams like Tokyo can test the finding on their own records.
[C5.3] Prominent reproducibility labels do not disguise uncertainty [P5.4]; they state plainly that methods and code were vetted while raw computations remained legally or practically closed. Refusal sacrifices real, maximum-possible scrutiny to protect an illusion of purity. Journals serve truth by verifying everything verifiable and labeling the rest.

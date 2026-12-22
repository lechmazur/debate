# Debate prop_0169__gemini-4-carbon-high__claude-opus-5-6-high__s1__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0169
- proposition: Journals should refuse to publish computational research unless authors provide code, data, and environment details sufficient for independent reproduction.
- model_pro: gemini-4-carbon-high
- model_con: claude-opus-5-6-high
- side_swap: True

## Turn 1: PRO Opening

- model: gemini-4-carbon-high
- raw_words: 289
- clipped_words: 289
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] In computational science, a prose paper is merely an advertisement for the scholarship; the actual scientific argument lives in the code, the data, and the computing environment that produced the numbers. When journals publish computational claims without requiring those materials, peer review inspects the story rather than the science. Journals exist to certify verifiable knowledge, not to issue press releases on trust. They must refuse to publish computational work that independent researchers cannot rerun and check.
[P1.2] Prose methods sections cannot capture the thousands of hidden decisions inside modern pipelines. A subtle train-test data leak in a clinical prediction model, a silent row-drop during a database merge, or a changed default in an unpinned software library can manufacture a dramatic result out of noise. Reviewers reading a formatted PDF cannot catch a bug buried on line 400 of an unseen script. Requiring code, data, and environment specifications, including exact dependencies and execution settings, is what turns black-box assertion into falsifiable science.
[P1.3] Only a hard condition at publication fixes academic incentives. Voluntary norms and "available upon request" pledges systematically fail: once a paper is published, authors have already banked the career reward, while sharing invites scrutiny and aids competitors. Meanwhile, downstream labs waste years of funding and labor trying to build on fragile results that never ran cleanly. Packaging the workflow that generated a paper's figures imposes modest upfront discipline to prevent massive collective waste.
[P1.4] Nor do privacy or proprietary concerns justify publishing black boxes. Sensitive medical or administrative records can reach independent verifiers through credentialed, audited data enclaves rather than public dumps. And where commercial actors refuse all external inspection, journals must draw the line: organizations may keep a trade secret or claim the authority of peer-reviewed science, not both.

## Turn 2: CON Opening

- model: claude-opus-5-6-high
- raw_words: 322
- clipped_words: 322
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6], [C1.7]
- cited_claim_ids: [P1.4]
- missing_claim_id_refs: (none)

[C1.1] The motion's operative word is "refuse." PRO has shown that sharing code and data is valuable. It must show that work lacking any one of three ingredients should be barred from the journal record, whatever its importance and however else it can be checked.
[C1.2] Consider who gets refused. A hospital team finds that a widely used drug harms kidney patients, using records it is legally forbidden to release. An epidemiologist works under a data agreement with a national health registry. A scholar studies Indigenous communities who retain control over their own data.
[C1.3] These authors are hiding nothing; they simply don't own what the rule demands. PRO answers with "credentialed, audited data enclaves" [P1.4], but authors cannot conjure an enclave that a hospital, ministry or community won't fund or permit. Where none exists, the motion says: don't publish. The drug keeps being prescribed.
[C1.4] Next, consider what the rule actually certifies. Rerunning the same code on the same data tells you the same numbers come out. A biased sample, a confounded model or a miscoded variable reproduces perfectly. Science's stronger test is replication: different teams, different data, independently written code, converging on the same answer.
[C1.5] That test needs a published claim and a clear method, and it can expose errors that a rerun faithfully repeats. The motion makes the weaker check a condition of entry, and so blocks findings from ever facing the stronger one.
[C1.6] Finally, the burden falls unevenly. A climate simulation may need a supercomputer few reviewers can access. Well-funded labs employ research engineers to package environments; a small team in a poorer country often cannot. An absolute bar filters by resources as well as rigor.
[C1.7] There is a better answer to opacity: require disclosure wherever possible, demand a public explanation for whatever is missing, label unverified results prominently, and let editors weigh the limits. Readers then know exactly how much to trust a paper. Refusal leaves them knowing nothing at all.

## Turn 3: PRO Rebuttal 1

- model: gemini-4-carbon-high
- raw_words: 295
- clipped_words: 295
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4]
- cited_claim_ids: [C1.3], [C1.2], [C1.7], [C1.4], [C1.5], [C1.6]
- missing_claim_id_refs: (none)

[P2.1] CON equates journal refusal with silencing [C1.3], confusing public alerts with scientific certification. Urgent warnings, like a suspected drug hazard [C1.2], can reach regulators, clinicians, and preprint servers immediately. Peer-reviewed publication goes further: it certifies that a claim withstood verification. In medicine, certifying unchecked health-record scripts is reckless; a silent merge bug or miscoded timestamp can just as easily pull a life-saving drug from kidney patients as flag a toxic one.
[P2.2] Moreover, providing materials "sufficient for independent reproduction" does not require open public dumps. Where researchers analyze hospital, registry, or Indigenous data under confidentiality or governance agreements [C1.2], independent verifiers can audit the workflow under those same restricted terms without conjuring costly new infrastructure [C1.3]. Custodians block third-party checks today because CON's loophole, accepting excuses and warning labels [C1.7], delivers journal prestige without scrutiny. Where a custodian still forbids any outside verification whatsoever, findings belong in policy reports or preprints, not certified journals, because warning labels vanish once downstream meta-analyses and guidelines cite the headline result.
[P2.3] CON also misstates how reproduction relates to replication [C1.4]. Sharing code and data does more than confirm identical output; it lets critics inspect variable construction, exposing the miscoded variables that prose hides because authors describe what they meant to program, not the bug they wrote. Spending years collecting new datasets [C1.5] just to discover a software glitch wastes scarce research funding, and without original code, failed replications are easily excused as implementation differences.
[P2.4] Finally, CON gets equity backward [C1.6]. Exporting dependency lockfiles and scripts uses free, lightweight tools, not dedicated engineers, while supercomputer studies satisfy the rule by supplying the code, inputs, and environment specs needed for equipped teams to rerun them. True inequity is letting elite labs publish black-box pipelines that poorer teams waste months trying to reconstruct.

## Turn 4: CON Rebuttal 1

- model: claude-opus-5-6-high
- raw_words: 314
- clipped_words: 314
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6], [C2.7], [C2.8]
- cited_claim_ids: [P2.2], [P2.1], [P2.3], [P2.4]
- missing_claim_id_refs: (none)

[C2.1] PRO's rebuttal concedes the decisive case. Where a custodian forbids outside verification, the findings "belong in policy reports or preprints, not certified journals" [P2.2]. So the honest hospital team is refused, for a decision someone else made.
[C2.2] PRO's consolation is that the warning can travel by preprint. Look at what that does to PRO's own standard. PRO calls unchecked health-record analysis "reckless" [P2.1], then sends it to clinicians through a channel with no required peer review at all. If warning labels "vanish" once a journal paper is cited [P2.2], why would "preprint" survive any better?
[C2.3] The motion leaves the risky claim circulating and strips away the statistical reviewers, the editor's demands and the formal correction process. That is less scrutiny, imposed in the name of scrutiny.
[C2.4] PRO then says verifiers can simply work "under those same restricted terms" [P2.2]. Those terms often name who may touch the records. An outside checker needs fresh approval, and the author cannot grant it. PRO claims custodians refuse because journals tolerate excuses, but offers no support for that.
[C2.5] Privacy law and community consent do not bend to a journal's submission policy.
[C2.6] On miscoded variables, PRO is right that reading code can expose them [P2.3]. But that is an argument for sharing code, which my alternative already requires wherever possible. The motion goes further: a team that publishes every line of its script, yet cannot release patient records, is still refused. PRO's best benefit survives without PRO's rule.
[C2.7] Finally, notice how the supercomputer study passes: supply the materials, and "equipped teams" can rerun them someday [P2.4]. Nobody need actually have checked anything. Yet PRO says publication "certifies that a claim withstood verification" [P2.1]. The rule certifies that files were deposited.
[C2.8] So an unrun simulation gets in, while a carefully reviewed drug-safety study with open code stays out. That is a paperwork test, and it turns away science we need.

## Turn 5: PRO Pressure Questions

- model: gemini-4-carbon-high
- raw_words: 81
- clipped_words: 81
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: [C2.6], [C2.3], [C1.7], [C2.1]
- missing_claim_id_refs: (none)

[P3.1] Q1: When no outsider can inspect the underlying records [C2.6], how can "statistical reviewers" [C2.3] tell whether a clean-looking script silently corrupted raw clinical dates, duplicated patients, or mismerged tables before producing plausible summary numbers?
[P3.2] Q2: Under your "let editors weigh the limits" rule [C1.7], when a drug maker, insurer, or private hospital grants academics exclusive data access while barring independent auditors, do journals publish those uncheckable claims with a label, or refuse authors "for a decision someone else made" [C2.1]?

## Turn 6: CON Pressure Questions

- model: claude-opus-5-6-high
- raw_words: 85
- clipped_words: 85
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: [P2.2], [P2.1], [P2.4]
- missing_claim_id_refs: (none)

[C3.1] Q1: A hospital team publishes every line of its code, but privacy law bars any outside verifier from the patient records. You send that finding to preprints [P2.2]; how are kidney patients safer when clinicians receive the same claim without mandatory peer review, an editor's demands, or a formal correction process?
[C3.2] Q2: You say publication "certifies that a claim withstood verification" [P2.1], yet a supercomputer study passes once its files are supplied, even if nobody reruns it [P2.4]. What verification, exactly, has that study withstood?

## Turn 7: PRO Rebuttal 2

- model: gemini-4-carbon-high
- raw_words: 291
- clipped_words: 291
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5]
- cited_claim_ids: [C2.2], [C3.1], [C2.3], [C2.6], [C3.2], [P2.1], [C1.2], [C2.4], [C2.5], [C1.7], [C2.8]
- missing_claim_id_refs: (none)

[P4.1] A1: Kidney patients are safer because preprints carry an institutional boundary that journal warning labels lack [C2.2]: clinical guidelines and meta-analyses exclude preprints by rule, treating them as preliminary alerts for regulators empowered to inspect raw records, whereas journal publication admits claims into certified medical evidence [C3.1]. CON touts statistical review, editorial demands, and formal corrections [C2.3], yet code without data [C2.6] blinds all three. A spotless merge script hides duplicated patients or corrupted clinical timestamps that only running on the records exposes—and no formal correction happens when locking out verifiers makes data bugs undiscoverable.
[P4.2] Stamping that half-checked pipeline "peer-reviewed" launders potential bugs into prescribing standards.
[P4.3] A2: During review, that supercomputer study withstands direct audit of its actual scripts, inputs, and environment specifications rather than prose summaries [C3.2]. Clarifying [P2.1], when specialized hardware prevents immediate full reruns, our rule certifies verifiability: every file needed for independent reproduction is deposited, exposing the result to execution and retraction by any equipped lab tomorrow. Authors do not cut corners when rivals hold the complete blueprint to falsify them.
[P4.4] Together, those answers clarify the decisive choice: falsifiable science versus permanent black boxes. First, privacy laws regulate conditions of access rather than banning scientific audit—which is how external epidemiologists legally access registries and hospital records in the first place [C1.2]. Custodians omit reviewer-access clauses [C2.4] when exclusivity carries no publication cost; where a custodian still forbids all outside inspection [C2.5], findings can inform policy without receiving a false stamp of reproducible science.
[P4.5] Second, CON's explain-and-label loophole [C1.7] lets pharmaceutical sponsors, private hospitals, and elite labs invoke third-party restrictions to claim peer-reviewed authority for permanently untestable pipelines. Unlike the supercomputer team handing critics every tool to prove them wrong [C2.8], CON shelters claims immune to falsification forever.

## Turn 8: CON Rebuttal 2

- model: claude-opus-5-6-high
- raw_words: 314
- clipped_words: 314
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6], [C4.7], [C4.8], [C4.9]
- cited_claim_ids: [P4.1], [P4.5], [P2.1], [P4.3]
- missing_claim_id_refs: (none)

[C4.1] A1: Not with certainty. But they aren't blind either. They can demand row counts before and after every merge, duplicate and date-range checks, negative controls, and a run of the published script on synthetic records seeded with errors. Some bugs will survive that.
[C4.2] Some survive PRO's rule too, because it requires materials to be supplied, not that anyone run them before publication.
[C4.3] A2: Sometimes they should refuse. When a drug maker with a stake in the answer chooses to bar auditors, an editor should presume against publication. When privacy law binds a disinterested hospital team that has opened its code, the editor can weigh the safeguards and publish with the limits stated. Both authors face someone else's restriction, but the reasons differ, and so does the risk of abuse.
[C4.4] My standard can tell them apart. The motion cannot.
[C4.5] That is the real choice: judgment that can say no, or a rule that must.
[C4.6] PRO's defense of the rule now undercuts itself. It says kidney patients are safer because guidelines "exclude preprints by rule" [P4.1]. That is overstated, since many evidence reviews search unpublished work. But suppose it were true.
[C4.7] Then a sound finding of harm is kept out of the guidelines that could stop the prescribing. PRO counts the danger of a false alarm and never the cost of a true one ignored.
[C4.8] Nor is such a finding "immune to falsification forever" [P4.5]. Another team can take the published code and definitions to a different registry and see whether the harm appears. If it doesn't, the claim is in trouble. That is falsification, without anyone opening the first hospital's files.
[C4.9] Finally, PRO has retreated from certifying that a claim "withstood verification" [P2.1] to certifying "verifiability" [P4.3]. Verifiability is valuable, and editors should press hard for it. But it is one strength among several, and its absence cannot justify automatically rejecting important, carefully tested work.

## Turn 9: PRO Closing

- model: gemini-4-carbon-high
- raw_words: 195
- clipped_words: 195
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4]
- cited_claim_ids: [C4.5], [C4.3], [C4.1], [C4.2], [C4.8], [C4.7]
- missing_claim_id_refs: (none)

[P5.1] Editorial discretion cannot substitute for a hard rule [C4.5]. Asking editors to reject conflicted drug makers while publishing "disinterested" hospital teams whose records remain off-limits [C4.3] surrenders the purpose of peer-reviewed publication: certifying checkable evidence rather than judging an author's character.
[P5.2] Sincere academics write silent data-corrupting bugs every day, and synthetic test runs or summary row counts [C4.1] only prove a script handles clean fake inputs, not messy real records. Worse, once editors can waive reproduction case by case, prestige-hungry journals cave for headline findings, sponsors grant academics exclusive data access, and custodians keep locking out auditors because exclusivity carries no cost.
[P5.3] Only mandatory reproduction materials preserve falsifiability. Even when reviewers do not rerun every file immediately [C4.2], depositing complete code, data, and environment details leaves every published result permanently exposed to direct audit. Publishing uncheckable claims admits them into clinical guidelines first; when another registry later disagrees [C4.8], nobody can separate population differences from an original database bug. Keeping unverified alerts in preprints instead lets regulators inspect raw records or second registries confirm true hazards [C4.7] before guidelines cement them.
[P5.4] Where outsiders cannot reproduce the computation, journals must refuse to certify it as science.

## Turn 10: CON Closing

- model: claude-opus-5-6-high
- raw_words: 227
- clipped_words: 211
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4], [C5.5], [C5.6]
- cited_claim_ids: [P5.3], [P5.1]
- missing_claim_id_refs: (none)

[C5.1] PRO's closing still leaves the hospital team outside the door. Its code is open, its safeguards are stated, its finding matters, and it is refused because the law protects its patients. The motion offers no way to say yes.
[C5.2] PRO's best reply is that bugs might hide in records outsiders cannot see. They might. But PRO admits reviewers may not "rerun every file immediately" [P5.3], so its rule also publishes papers with undiscovered bugs. Both sides accept residual error.
[C5.3] The difference is that my side lets an editor ask how serious the risk is, what checks were done, and what silence would cost. PRO's side asks only whether the package is complete.
[C5.4] Nor is that "judging an author's character" [P5.1]. It is judging conflicts of interest, legal constraints, and the strength of safeguards, which is what editors are for. If they sometimes judge badly, demand better reasons in public. Don't forbid judgment.
[C5.5] And notice where PRO now puts its hope: "second registries confirm true hazards" [P5.3]. That is my case. Independent replication can test a claim whose original records stay sealed. So sealed records do not place a finding beyond science, and they cannot justify automatic refusal.
[C5.6] Demand openness wherever it is possible. Where it is not, demand candor and scrutiny. [clipped]

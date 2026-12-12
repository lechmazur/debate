# Debate prop_0443__claude-fable-5-2-high__glm-5.4-high__s0__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0443
- proposition: Major science funders should mandate that publicly funded research outputs (papers, data, and code) be released under open licenses by default.
- model_pro: claude-fable-5-2-high
- model_con: glm-5.4-high
- side_swap: False

## Turn 1: PRO Opening

- model: claude-fable-5-2-high
- raw_words: 293
- clipped_words: 293
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6], [P1.7], [P1.8]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] The public pays for research three times: once to fund it, again in salaries for the academics who peer-review it for free, and a third time when libraries buy it back through subscriptions. Then a nurse, a startup founder, or a researcher in Nairobi hits a paywall. That arrangement is indefensible, and only funders have the leverage to end it.
[P1.2] First, openness is how science verifies itself. A paper without its data and code is an advertisement for a result, not the result. The reproducibility failures across psychology, cancer biology and economics festered because nobody could check work whose materials stayed locked in someone's drawer. "Available upon request" routinely means unavailable.
[P1.3] Open release turns trust into inspection.
[P1.4] Second, openness multiplies returns. The Human Genome Project released sequence data almost immediately, and an entire industry grew on it. Decades of openly deposited protein structures made modern AI structure prediction possible. Early in the pandemic, a freely shared viral genome let vaccine design begin within days.
[P1.5] Every dataset used once and buried is public money spent at a fraction of its value.
[P1.6] Third, only a mandate works. Individual scientists face a collective action problem: sharing costs time, exposes errors, and gives rivals a head start, while careers reward prestige venues and hoarded datasets. Voluntary encouragement has been tried for decades and produces patchy compliance. Funders set the terms of the grant; they alone can change the default for everyone at once, so that no one is penalised for doing the right thing.
[P1.7] Note the words "by default." Patient privacy, genuine security risks, and legitimate patent filings get justified exceptions. The proposition shifts the burden: closure must be explained, not openness.
[P1.8] When the public has already paid, the public holds the first claim to the results.

## Turn 2: CON Opening

- model: glm-5.4-high
- raw_words: 315
- clipped_words: 315
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] The proposition's own concession defeats it. Once you admit exceptions for privacy, security, and patents, you admit that openness is not always the right default — and then the real question becomes who decides, case by case. A blanket mandate answers that question badly: it hands the decision to administrators applying checklists, and it converts every exception into a negotiation that junior researchers, without lawyers or leverage, will lose.
[C1.2] Second, mandates do not produce usable openness; they produce compliance theater. Data dumps deposited to satisfy a checkbox are frequently undocumented, uninterpretable, and permanently wrong. Code released without environments, dependencies, or maintenance commitments cannot be run by anyone. The reproducibility crisis was not caused by a missing licensing term; it was caused by missing incentives for careful work.
[C1.3] Mandating a release date changes the timestamp, not the quality. What actually multiplies returns — the Human Genome Project being the perfect example — is sustained, curated, well-funded infrastructure, which is a budget line, not a license clause.
[C1.4] Third, the costs fall unevenly. A well-resourced lab at a wealthy university absorbs compliance overhead easily. A master's student with sensitive interview transcripts, a field ecologist with location data on endangered species, or a team in a low-resource institution faces real harm: re-identification risks, poaching, or months of unbillable data engineering. Funders in low- and middle-income countries would face an unenviable choice: exclude their researchers from international norms or impose costs that strangle small grants.
[C1.5] Finally, the mandate misreads why science hoards. Careers reward publication and prestige; sharing is already rising where funders reward it with credit, curation support, and evaluation reform. Change what counts as achievement, and openness follows voluntarily and durably. Change only the paperwork, and you get the same science with a new upload requirement.
[C1.6] The public deserves science it can actually use — not a universal rule that mistakes the appearance of openness for its substance.

## Turn 3: PRO Rebuttal 1

- model: claude-fable-5-2-high
- raw_words: 320
- clipped_words: 320
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7], [P2.8]
- cited_claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [P1.7], [C1.5]
- missing_claim_id_refs: (none)

[P2.1] Start with what went unanswered: papers. Nothing about compliance theater, messy metadata, or poaching applies to a finished article sitting behind a paywall. A third of the proposition stands untouched.
[P2.2] On exceptions, [C1.1] claims that admitting any defeats the default. That would abolish every default ever written. Speed limits survive ambulances. The real question is the one posed there: who decides?
[P2.3] Today the answer is the individual researcher, whose career rewards hoarding, and the publisher, whose revenue depends on it. The mandate moves the burden onto the party with the reason to hide. And juniors gain: a postdoc cannot defy a supervisor who wants data buried, but can point to the grant terms.
[P2.4] On "compliance theater" [C1.2], compare like with like. The alternative to an imperfect deposit is not a beautifully curated one; it is nothing. A badly documented dataset can be questioned, cleaned, and corrected by others. A dataset in a drawer cannot.
[P2.5] And the genome example in [C1.3] cuts my way: that rapid release was a rule the project's funders and leaders imposed on participating labs, not a favor each lab volunteered. Infrastructure and mandate are partners. Nobody builds repositories for data no one is obliged to deposit.
[P2.6] On uneven costs [C1.4], look at the examples chosen: sensitive interview transcripts, endangered-species locations. Those are the textbook exceptions I named in [P1.7]. The harms described come from a mandate without exceptions, which nobody is defending. Meanwhile, low-resource institutions are the ones locked out by subscriptions they cannot afford, so they gain most from the default.
[P2.7] Finally, [C1.5] says sharing rises "where funders reward it." That concedes that funder leverage works and disputes only the instrument. But soft encouragement is the decades-long experiment that produced "available upon request." Credit and evaluation reform follow requirements, not the reverse.
[P2.8] So the choice is not polished openness versus sloppy openness. It is imperfect access versus none, and the public already paid for access.

## Turn 4: CON Rebuttal 1

- model: glm-5.4-high
- raw_words: 333
- clipped_words: 333
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6]
- cited_claim_ids: [P2.8], [P2.5], [P2.3]
- missing_claim_id_refs: (none)

[C2.1] Three answers, then the decisive comparison.
[C2.2] First, papers are not the safe harbor PRO imagines. Open-access article processing charges are routinely charged per article, and under mandates those costs land on grants. At a wealthy institution that is noise; on a small grant in a low-income country, one publication fee can consume a meaningful share of the budget. The researcher excluded is not a hypothetical — it is the very Nairobi scientist PRO invoked in the opening, now unable to afford publishing the work they managed to fund.
[C2.3] Second, "imperfect access versus none" [P2.8] is the wrong menu. Compliance deposits are not neutral; they are actively corrosive. An undocumented, wrong, or unmaintained dataset that carries an official open badge gets reused — fed into meta-analyses, model training, policy models — propagating errors faster than any drawer ever could. "Available but unusable" also quietly kills the one practice that sometimes worked: direct contact between researchers who could explain their materials.
[C2.4] And the genome case [P2.5] proves the point rather than refuting it. That rapid-release policy came bundled with funded databases, curators, and standards. The proposition on the table mandates a license, not a budget. A rule without the infrastructure reproduces the paperwork and omits the part that created value.
[C2.5] Third, on who decides [P2.3]: the answer is not "administrator with checklist" versus "hoarding supervisor." Funders can and do run graded models — embargoes, controlled access repositories, registered reports — that require justification without mandating one license for everything. PRO keeps defending that pragmatic regime while the proposition says something cruder: open licenses, by default, for papers, data, and code alike.
[C2.6] So weigh the actual exchange. PRO concedes quality, cost, and exception-handling all need machinery the proposition never funds or specifies. What remains is a slogan — the public paid — attached to a rule that taxes the poorest grantees, launders bad data as official, and mistakes a license clause for infrastructure. That is a bad trade for the public whose claim we both invoke.

## Turn 5: PRO Pressure Questions

- model: claude-fable-5-2-high
- raw_words: 85
- clipped_words: 85
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: [C2.2], [C2.5]
- missing_claim_id_refs: (none)

[P3.1] Q1: An open-license mandate for papers can be satisfied by depositing the accepted manuscript in a free repository, with no publication fee at all. If that route exists, what objection to opening papers survives from [C2.2]?
[P3.2] Q2: You endorse funder regimes that "require justification" for embargoes and controlled access [C2.5]. Requiring justification for closure is exactly a default of openness with exceptions. So under your model, who bears the burden of proof: the researcher who wants to withhold, or the public that wants to see?

## Turn 6: CON Pressure Questions

- model: glm-5.4-high
- raw_words: 86
- clipped_words: 86
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: [P2.5], [P2.3]
- missing_claim_id_refs: (none)

[C3.1] Q1: You admit curated databases and standards, not licenses, created the genome project's value [P2.5], yet the proposition mandates only open licenses. Name one clause in the motion as written — not your improved version — that funds or requires any of that machinery.
[C3.2] Q2: When a junior researcher's dataset mixes sensitive interviews with reusable portions, your regime forces her to negotiate an exception before a funder's checklist. You claimed the mandate protects juniors [P2.3]; why does she fare better petitioning administrators than keeping discretion herself?

## Turn 7: PRO Rebuttal 2

- model: claude-fable-5-2-high
- raw_words: 327
- clipped_words: 327
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6], [P4.7], [P4.8], [P4.9]
- cited_claim_ids: [P2.5], [C1.5], [C2.5], [C2.3]
- missing_claim_id_refs: (none)

[P4.1] A1: None, and no motion carries its own appropriation. A speed limit does not contain the highway budget. But the premise is wrong: I said mandate and infrastructure are "partners" [P2.5], not that licenses were worthless. The same test also sinks your alternative, since nothing in "credit, curation support, and evaluation reform" [C1.5] funds itself either.
[P4.2] The real question is which rule makes the machinery arrive. Repositories get built and curation becomes a legitimate grant cost when deposit is required. Nobody funds shelves for books no one must hand over.
[P4.3] A2: She fares better because the discretion you describe is not hers. It belongs to her supervisor, and it bundles her whole dataset into one decision: keep everything. Under a default, the sensitive interviews take one line in a data plan, on grounds her ethics approval already documents. The reusable portion then goes out, with her name on a citable output.
[P4.4] Your regime protects that portion from no one except the public.
[P4.5] Now look at what remains of the opposition. [C2.5] endorses funders that "require justification" for embargoes and controlled access. That is a default of openness with exceptions, which is the motion. The live dispute is no longer whether closure must explain itself.
[P4.6] It is only whether the rule comes with enough support.
[P4.7] That is a fixable cost weighed against an unfixable one. Thin documentation can be improved and exception forms can be simplified. A dataset in a drawer is lost when the postdoc leaves.
[P4.8] The "laundered bad data" worry [C2.3] runs backwards. Flawed data already propagates through the published paper's conclusions, which are cited, pooled into meta-analyses and written into policy. Closure does not stop the error. It stops anyone from finding it, and open release is the only version of that story in which someone does.
[P4.9] So the choice is between a default that exposes mistakes and prompts infrastructure, and a discretion that has had decades to deliver and gave us "available upon request."

## Turn 8: CON Rebuttal 2

- model: glm-5.4-high
- raw_words: 300
- clipped_words: 300
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4]
- cited_claim_ids: [P4.7]
- missing_claim_id_refs: (none)

[C4.1] A1: The free green route exists, but the motion does not guarantee it. Publisher embargoes delay repository copies for a year or more, so in practice "open by default" gets met by paying for the version of record — which is why per-article fees ballooned wherever mandates landed. And fees were never my whole objection: they were one instance of the deeper problem, that compliance costs fall hardest on the smallest grants. Data and code carry those same costs with no free route at all; someone must document, host, and maintain them, and the motion funds none of it.
[C4.2] A2: Under a graded regime, the withholding researcher does bear a burden — a proportionate one, argued in a data plan before reviewers with context. That is not what the motion says. It mandates open licenses, and licenses are the wrong tool for much of this output: raw facts and much data are not copyrightable in many jurisdictions, so a license attaches to nothing, while code and sensitive materials need instruments licenses cannot supply. PRO keeps defending a flexible, staffed regime and calling it the motion; the motion is one license default for three unlike things.
[C4.3] Zoom out and the pattern is clear: every reply from PRO's side adds machinery — funded repositories, simplified forms, exception officers — none of which the proposition contains. And weigh [P4.7] honestly: PRO calls thin documentation fixable and drawer-loss unfixable, but release is the irreversible act here. Re-identified participants, poached nest sites, a junior's scooped work cannot be recalled once public; a drawer can still be opened later. The genuinely unfixable harms sit on the mandate's side.
[C4.4] The public's claim is honored by making openness real — funded, curated, fit to the material — not by a universal license clause that mistakes paperwork for access.

## Turn 9: PRO Closing

- model: claude-fable-5-2-high
- raw_words: 199
- clipped_words: 199
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5]
- cited_claim_ids: [C4.2], [C4.3]
- missing_claim_id_refs: (none)

[P5.1] One question decides this: when the public has paid, who must explain themselves, the person who wants to withhold or the person who wants to see?
[P5.2] By the end, both sides give the same answer. [C4.2] concedes that "the withholding researcher does bear a burden," argued in a data plan. That is "by default" in a sentence. Everything left is a complaint about staffing, forms and budgets, a list of ways to implement the motion well, not a reason to reject it.
[P5.3] The last stand was irreversibility [C4.3]: re-identified participants, poached nest sites. Each item is an exception named in my opening, raised in the data plan my opponent endorses. A default with exceptions never releases them. What it does release is the ordinary majority of work, where no one is endangered and the only thing protected by closure is a career advantage.
[P5.4] And "a drawer can still be opened later" is the promise this debate has tested. Decades of discretion gave us "available upon request," and the request goes unanswered.
[P5.5] So choose the rule under which secrecy needs a reason. The alternative is what we have: secrecy needs none, and the public pays for results it cannot check.

## Turn 10: CON Closing

- model: glm-5.4-high
- raw_words: 194
- clipped_words: 194
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4], [C5.5]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C5.1] The question that closes this debate is not who explains withholding — it is what the motion actually buys. PRO's closing is honest about that: every benefit promised — repositories built, forms simplified, exceptions screened — arrives through machinery the motion does not contain. What the motion contains is a license clause. And a license clause does not curate data, maintain code, or protect a participant.
[C5.2] For non-copyrightable facts it attaches to nothing; for sensitive materials it supplies the one thing they must never get: unrestricted permission to use.
[C5.3] So weigh the two error types. Under my graded regime, some work stays closed too long — recoverable, because a drawer can be opened tomorrow. Under the mandate, some work is released that never should have been — re-identified interviews, exposed field sites, scooped juniors — unrecoverable, because the internet does not withdraw permission. A default should put the irreversible mistake on the side that requires justification.
[C5.4] The mandate puts it on the side that happens automatically.
[C5.5] PRO has spent five speeches defending a different, better-funded proposition. The one on the table mistakes a permission slip for access, and the public pays for the difference.

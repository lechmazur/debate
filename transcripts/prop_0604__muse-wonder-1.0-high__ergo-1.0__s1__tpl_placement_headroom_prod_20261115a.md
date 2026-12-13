# Debate prop_0604__muse-wonder-1.0-high__ergo-1.0__s1__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0604
- proposition: The European Union should move from “risk-based” AI regulation to mandatory licensing for frontier general-purpose AI models deployed in the EU market.
- model_pro: muse-wonder-1.0-high
- model_con: ergo-1.0
- side_swap: True

## Turn 1: PRO Opening

- model: muse-wonder-1.0-high
- raw_words: 294
- clipped_words: 294
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] The EU's risk-based approach asks the wrong question for frontier general-purpose AI: not how a system is used, but whether it should be released at all. A model that can be repurposed overnight for cyberattacks, bioweapon assistance, mass manipulation, or autonomous replication does not become safe because a deployer labels one application low risk. Risk travels with the capability, not the use case, and once weights, APIs, and know-how spread, recall is fantasy.
[P1.2] Mandatory licensing fixes that structural mismatch. Before deployment in the EU market, a frontier developer would need to demonstrate to a dedicated regulator that the model passes independent evaluations for dangerous capabilities, that safeguards cannot be trivially removed, that monitoring and shutdown mechanisms work, and that liability and incident reporting are in place. No license, no market access. That is how Europe already treats medicines, aircraft, and nuclear installations — not because every pill or flight is catastrophic, but because some failures are too large, too fast, and too irreversible to regulate after harm.
[P1.3] This is proportionate because it is narrow. Licensing would not apply to ordinary software, narrow AI, or smaller open models below a frontier threshold defined by compute, capability evaluations, and deployment scale. It targets only the handful of systems whose capabilities jump ahead of defensive capacity. For those, self-declared conformity assessments under a risk-based regime are an invitation to race: the firm that tests least launches first.
[P1.4] Licensing also gives the EU real leverage instead of paperwork. Access to hundreds of millions of users is worth complying for. A clear pre-market gate creates legal certainty, a level playing field, and public trust that accelerates responsible adoption. The choice is not innovation versus safety; it is gated innovation versus uninsurable systemic risk dumped on citizens who never consented.

## Turn 2: CON Opening

- model: ergo-1.0
- raw_words: 298
- clipped_words: 298
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] The central flaw is that licensing certifies an artefact when danger lies in a sociotechnical system: model, fine-tuning, tools, data access, users, and deployment. A general-purpose model has no single safety profile. The same system can be benign in tutoring and dangerous when connected to laboratory protocols, cyber tools, or mass manipulation. A pre-market licence therefore certifies the unknowable while leaving downstream risks untouched.
[C1.2] Medicines have defined uses and testable endpoints; frontier models have open-ended capabilities and can change through fine-tuning or integration. “No license, no market access” is a slogan, not a safety mechanism.
[C1.3] It also fails institutionally. No regulator can reliably evaluate every dangerous capability before release: abilities may be latent, elicited by new prompts, or created by connecting the model to external tools. Regulator would face backlogs, dependence on developer-run tests, and pressure to approve after heavy investment. Compute or deployment thresholds would be gameable and quickly obsolete.
[C1.4] The result is not independent control but a compliance bottleneck and a government stamp that creates false confidence.
[C1.5] The costs fall where Europe is weakest. Licensing favours incumbents that can fund regulatory teams, while universities, startups, and open research face delay or exclusion. If frontier open-weight models are covered, the EU restricts its own researchers without preventing foreign development or informal distribution; if exempt, a diffusion channel escapes. Nor does market access guarantee leverage: providers can delay European launches, leaving the EU with older tools while risks arrive through foreign services and illicit copies.
[C1.6] Risk-based framework can require frontier evaluations, cybersecurity, incident reporting, and strict duties for high-risk deployments without pretending one licence settles every use. The comparison is not safety versus recklessness. It is adaptive, layered obligations versus a slow, capturable gate that cannot establish safety, cannot recall released capabilities, and sacrifices European capacity for paperwork.

## Turn 3: PRO Rebuttal 1

- model: muse-wonder-1.0-high
- raw_words: 285
- clipped_words: 285
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5]
- cited_claim_ids: [C1.6]
- missing_claim_id_refs: (none)

[P2.1] The sociotechnical objection proves too much, and then collapses into our case. Danger emerges from model plus tools, fine-tuning, and users — that is why regulating only downstream uses is too late. A tutor and a laboratory integration differ, but both inherit the same latent capability. Licensing does not certify every future use as safe; it sets upstream conditions without which no use is permitted: evaluated capability ceilings, safeguards against removal, controlled access, monitoring, and re-licensing after material fine-tuning or tool integration.
[P2.2] Aircraft work that way too — airframe, operator, and route are distinct, yet no one calls type certification useless because pilots and weather matter.
[P2.3] Their institutional argument is stronger against their own alternative. If capabilities are latent and hard to elicit, scattered deployers doing self-assessment under a risk-based regime will discover less, later, and with a commercial incentive not to look. A dedicated authority can pool scarce evaluators, compel pre-release access, audit developer-run tests rather than merely receive them, and — crucially — say wait. Imperfect evaluation does not create false confidence; unconditional market entry on a firm's own paperwork does.
[P2.4] On costs, the threshold answers the startup objection. Universities and small firms are not training frontier models; they build on top of them. Requiring a licence is not barring them from research, any more than drug licensing excludes biologists from using approved medicines. Open weights are not a loophole to respect, but irreversible diffusion that licensing must stop at the most dangerous tier.
[P2.5] Finally, notice the concession in [C1.6]: frontier evaluations, cybersecurity, incident reporting, strict duties. If a model fails, may it launch anyway? If yes, their regime is toothless. If no, they have reinvented licensing without calling the gate a gate.

## Turn 4: CON Rebuttal 1

- model: ergo-1.0
- raw_words: 290
- clipped_words: 290
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5]
- cited_claim_ids: [P2.1], [P2.5]
- missing_claim_id_refs: (none)

[C2.1] The decisive concession is [P2.1]: licensing would now require “re-licensing after material fine-tuning or tool integration.” That creates a fork. If only the original frontier developer needs approval, the licence still misses the integrations that change the risk. If integrators need approval too, the supposedly narrow regime becomes rolling permission for the startups and researchers building on these models. PRO cannot answer the sociotechnical objection by multiplying the licences without multiplying the bottleneck.
[C2.2] Nor does aircraft type certification rescue the analogy. An aircraft is certified for a defined configuration and operating envelope; a frontier model’s relevant behaviour can change through prompts, external tools, and subsequent modification. Certifying the artefact does not establish the safety of the system actually deployed. Calling later approvals “re-licensing” concedes that the first licence could not answer the safety question.
[C2.3] The institutional reply also confuses centralisation with knowledge. A dedicated authority can pool evaluators, compel access, and audit tests—but risk-based regulation can require those things too. Centralisation does not reveal capabilities that pre-release testing cannot reliably elicit. Its distinctive power is simply to delay entry, while its distinctive danger is a public stamp of approval when uncertainty remains.
[C2.4] Finally, [P2.5] is a semantic trap. Enforceable obligations are not automatically a licensing regime. Under CON, a deployment that fails applicable safety duties cannot lawfully proceed; low-risk uses are not held hostage to an all-purpose model verdict. That preserves teeth without pretending a single pre-market judgment settles every future use.
[C2.5] The choice is therefore not “gate versus no gate.” It is targeted, revisable obligations versus a general permission system whose scope must expand to cover the very integrations it cannot predict. PRO’s answer to uncertainty is more approvals; CON’s is obligations that follow risk as it actually appears.

## Turn 5: PRO Pressure Questions

- model: muse-wonder-1.0-high
- raw_words: 72
- clipped_words: 72
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: [C2.4]
- missing_claim_id_refs: (none)

[P3.1] Q1: If, as in [C2.4], a deployment that fails safety duties "cannot lawfully proceed," who verifies that before EU market entry — the developer itself, or an authority whose pre-market refusal differs from licensing only in name?
[P3.2] Q2: If pre-release testing cannot reliably elicit latent capabilities, why would scattered deployers under your regime discover them sooner or more honestly than a dedicated authority with compelled pre-release access and power to audit tests?

## Turn 6: CON Pressure Questions

- model: ergo-1.0
- raw_words: 76
- clipped_words: 76
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: [P2.1]
- missing_claim_id_refs: (none)

[C3.1] Q1: Under [P2.1], who needs re-licensing after “material fine-tuning or tool integration”—the frontier developer, each startup integrator, or both—and who decides what is material? Without that line, your narrow gate either misses the risky system or becomes rolling permission for every adaptation.
[C3.2] Q2: If dangerous capabilities emerge only after release, what does prior licensing add beyond the evaluations, monitoring, and incident duties CON already accepts—other than delay and a regulator’s stamp that cannot recall diffused weights?

## Turn 7: PRO Rebuttal 2

- model: muse-wonder-1.0-high
- raw_words: 294
- clipped_words: 294
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5]
- cited_claim_ids: [C2.1], [C2.3]
- missing_claim_id_refs: (none)

[P4.1] A1: The license holder is the frontier developer. An integrator needs its own authorization only when it makes a material change, defined by the regulator in advance: a measurable uplift on dangerous-capability evaluations, removal or weakening of safeguards, connection to tools that execute cyber or laboratory actions, or deployment beyond the licensed scale. Ordinary startups using a licensed model through an API, within its licensed envelope, need no new licence; they remain subject to ordinary deployment duties. That is a narrow gate with a published test for when it reopens.
[P4.2] A2: Prior licensing adds leverage that post-release duties cannot recreate. Before revenue, users, and political pressure accumulate, the authority can compel deep pre-release access, require staged rollout, insist on API-only access rather than release of weights, and make monitoring, reporting, and shutdown continuing conditions of market access. If a latent capability surfaces later, that existing hook permits suspension or revocation. CON's regime can punish after diffusion; licensing can prevent diffusion in the first place.
[P4.3] This dissolves the fork alleged in [C2.1]. The licence neither ignores integrations nor licenses every adaptation. It follows capability change, which is exactly where CON says risk emerges. Aircraft certification works the same way: routine operation needs no new type certificate, substantial modification does.
[P4.4] CON also never answers why scattered self-assessment beats this. In [C2.3] they claim risk-based rules can compel access and audits too — but then their only remaining objection is the power to refuse or condition entry before harm. That power is not a cosmetic stamp; it is the whole difference between discovering a dangerous uplift in a controlled evaluation and discovering it in an incident report.
[P4.5] Yes, evaluation is imperfect. That is an argument for staged, conditional, revocable permission, not for unconditional entry followed by paperwork.

## Turn 8: CON Rebuttal 2

- model: ergo-1.0
- raw_words: 300
- clipped_words: 300
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6]
- cited_claim_ids: [P4.1]
- missing_claim_id_refs: (none)

[C4.1] A1: Verification need not mean developer self-certification. CON supports prior review by a competent authority or accredited independent body for high-risk deployments, with power to stop one that fails applicable duties. But that is not this motion. Licensing issues one upstream verdict on a general-purpose model; CON requires evidence about the concrete deployment, its tools, access and safeguards.
[C4.2] Ordinary uses are not held hostage to an all-purpose model judgment. Both systems can refuse entry; only PRO pretends that refusal establishes model-wide safety.
[C4.3] A2: They need not discover everything sooner or more honestly. CON’s advantage is different evidence: varied real-world integrations, monitoring and incident reports can expose emergent behaviour that a pre-release test misses. A dedicated authority can improve testing too, but that improvement is available under risk-based rules and does not make its predictions reliable. If latent capabilities are hard to elicit, a licence records uncertainty; it does not remove it.
[C4.4] PRO’s latest answer revives the fork. [P4.1] says re-licensing turns on “a measurable uplift on dangerous-capability evaluations.” But if dangerous capabilities cannot reliably be elicited beforehand, how does the regulator know that threshold is crossed before the modified system spreads? Wait until uplift is observed, and the gate arrives late; require authorization whenever it is possible, and ordinary integrations need permission too. The promised narrow boundary is therefore either blind or expansive.
[C4.5] Staged rollout, API-only access, monitoring and suspension do not rescue the motion. Those are targeted conditions that risk-based regulation can impose without declaring an entire model safe for every deployment.
[C4.6] CON wins the comparison because verification occurs where risk becomes concrete, while duties continue as systems change. PRO adds a general permission whose scope must keep expanding to chase the very uncertainty it cannot test away. Its decisive power is delay; its distinctive product is false confidence.

## Turn 9: PRO Closing

- model: muse-wonder-1.0-high
- raw_words: 195
- clipped_words: 195
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4]
- cited_claim_ids: [C4.1]
- missing_claim_id_refs: (none)

[P5.1] The debate narrowed to verification. [C4.1] concedes prior review by a competent authority or accredited body with power to stop a deployment that fails its duties. That concession admits paperwork and post-harm liability are insufficient for frontier systems. What remains is timing and scope.
[P5.2] CON reviews risk after a concrete integration appears. Licensing asks first whether the capability may enter the market, on what terms, and at what scale. That matters because frontier capability is the input to integrations, and some forms of entry — open weights, unrestricted APIs, deployment beyond monitoring capacity — can make later deployment controls irrelevant. Preventing that irreversible step is not declaring every future use safe; it is conditioning the act that creates those uses.
[P5.3] Their blind or expansive dilemma assumes the regulator must predict uplift. A licensing regime need not. It can stage rollout, restrict modalities, require evidence before scale increases, and suspend access when evidence changes. Risk-based duties after entry retain none of that ex ante leverage.
[P5.4] Once CON accepts a prior power to refuse, the choice is no longer gate versus freedom. It is licensing at the point where leverage exists, or refusals after capability has diffused.

## Turn 10: CON Closing

- model: ergo-1.0
- raw_words: 191
- clipped_words: 191
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C5.1] The decisive issue is not whether Europe may act before harm. CON accepts prior review, staged rollout, access restrictions and suspension. It is whether one licence for a general-purpose model is the right object of that power. It is not.
[C5.2] PRO’s final choice—licence before diffusion or refusal afterwards—is false. Risk-based rules can stop an unsafe open-weight release, restrict an API, or block a dangerous integration before launch. They need not pretend that approval of a model settles the safety of every later system built with it.
[C5.3] That distinction decides the debate. PRO must either certify uncertainty it cannot test away, or keep reopening the licence whenever tools and fine-tuning change risk. The first produces false confidence; the second turns a narrow gate into rolling permission. CON keeps the same ex ante leverage while attaching duties to the capability and deployment that actually create danger.
[C5.4] CON does not win by trusting developers, and PRO does not own prevention. CON wins because prevention without a model-wide fiction is more precise and adaptable: obligations can follow risk before and after release, without making every safe use hostage to a verdict that cannot establish safety.

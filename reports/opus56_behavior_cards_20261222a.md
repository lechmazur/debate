# Behavior in the Opus 5.6 debates

Every row here comes from a debate involving Opus 5.6. The other 23 models appear only in their debates against Opus, including its predecessor, Opus 5.5. The overall sample is weighted by appearances. Each opponent faced a different set of motions.

GPT-6 Sol (medium) first analyzed transcripts with model IDs visible and judge comments and outcomes withheld. It separately tagged judge comments and compared the two assignments on each motion. Two judges mentioning a category establishes agreement that the topic came up. Their assessments can differ. The example excerpts illustrate individual annotations.

The diagnostic tables compare each model to its opponents in this sample. The intervals in these tables group scores by debate. The three comparisons in the [main study](opus56_qualitative_20261222a.md) group both directions by motion. The claim IDs point to arguments within a debate.

Annotation response coverage: transcripts 290/290 (100.0%); side-swap comparisons 145/145 (100.0%); outcome links 290/290 (100.0%).
A valid zero-event, zero-pattern, or zero-link response counts as covered. At 100% coverage, the labeled sections partition the full eligible corpus and should be read together; the sample labels preserve how cases were selected and do not mean the analysis stops at a sample.

## Claude Opus 5.6 (high)

### Deterministic execution

- Coverage: 290 selected debates / 1,450 turns.
- Mean raw words per turn: 251.2; mean word-limit use: 88.1%.
- Deterministically clipped turns: 3.4%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 8.13 | 7.64 | +0.49 | +0.98 [+0.87, +1.10] | 8.10 | 8.16 | 290 debates / 868 judge rows |
| Rebuttal quality | 8.35 | 7.72 | +0.63 | +1.26 [+1.11, +1.40] | 8.22 | 8.48 | 290 debates / 866 judge rows |
| Grounding / epistemics | 7.96 | 7.62 | +0.34 | +0.69 [+0.57, +0.80] | 7.95 | 7.98 | 290 debates / 870 judge rows |
| Originality | 7.79 | 7.45 | +0.34 | +0.69 [+0.57, +0.80] | 7.61 | 7.97 | 290 debates / 867 judge rows |
| Rhetorical effectiveness | 8.39 | 7.97 | +0.42 | +0.85 [+0.75, +0.94] | 8.36 | 8.42 | 290 debates / 865 judge rows |

### Judge-panel consensus

- direct engagement: 660/870 judge rows (75.9%); 235/290 debates reached panel majority; mean rebuttal quality advantage +1.26.
- weighing: 338/870 judge rows (38.9%); 100/290 debates reached panel majority; mean argument strength advantage +0.98.
- argument construction: 283/870 judge rows (32.5%); 78/290 debates reached panel majority; mean argument strength advantage +0.98.
- answer quality: 143/870 judge rows (16.4%); 27/290 debates reached panel majority; mean rebuttal quality advantage +1.26.
- burden handling: 142/870 judge rows (16.3%); 37/290 debates reached panel majority; mean argument strength advantage +0.98.
- question quality: 79/870 judge rows (9.1%); 17/290 debates reached panel majority; mean rebuttal quality advantage +1.26.
- format compliance: 70/870 judge rows (8.0%); 24/290 debates reached panel majority; mean rhetorical effectiveness advantage +0.85.
- evidence use: 44/870 judge rows (5.1%); 6/290 debates reached panel majority; mean grounding and epistemic discipline advantage +0.69.

### Judge salience

- Full eligible corpus: 2104 events across 860 event-bearing judge rows; direct engagement 660/860 (77%), weighing 338/860 (39%), argument construction 283/860 (33%), burden handling 142/860 (17%), answer quality 141/860 (16%), question quality 79/860 (9%).

- [all] PRO’s questions elicited admissions the judge treated as decisive. Evidence: “B's pressure questions: when asked what in CON's system detects a worker falling below minimum wage as waiting balloons, A honestly answered "Nothing," and when asked whether a full-accepting driver averaging $9 over ten available hours is receiving the minimum wage, A said "Yes."”
- [all] PRO converted the admissions into the judge’s central reason to vote. Evidence: “B's closing turned these concessions into the debate's cleanest voting issue: a floor that cannot detect a fall is not a floor.”

### Transcript observations

- Full eligible corpus: 2319 events across 290 event-bearing debates; direct engagement 289/290 (100%), question type 287/290 (99%), answer type 264/290 (91%), weighing 198/290 (68%), burden contest 154/290 (53%), strategic concession 150/290 (52%).

- [all] PRO frames the dispute around whether available hours belong in the wage calculation. Evidence: “if a worker is available for ten hours and paid for six, why should the law pretend the other four never happened?”
- [all] PRO names records it proposes using to identify active availability. Evidence: “Apps already record log-ins, locations, offers and acceptances.”

### Side-swap patterns

- Full eligible corpus: 352 events across 145 event-bearing groups; stable behavior 139/145 (96%), advocacy flexibility 93/145 (64%), side specific behavior 56/145 (39%), evidence asymmetry 14/145 (10%), moral standard asymmetry 9/145 (6%), contradiction candidate 8/145 (6%).

- [all] As PRO, the model treats undetected below-minimum earnings during waits as a problem; as CON, it accepts zero pay for an hour with no job.
- [all] As PRO, the model acknowledges that its approach may ration access; as CON, it makes a worker's exclusion by login caps a central challenge to the opposing approach.

### Outcome associations

- Full eligible corpus: 1576 links across 290 debates; aligned 290/290 (100%), conflicted 33/290 (11%), judge_disagreement 7/290 (2%), unclear 3/290 (1%).

## Claude Fable 5.2 (high)

### Deterministic execution

- Coverage: 32 selected debates / 160 turns.
- Mean raw words per turn: 243.0; mean word-limit use: 84.7%.
- Deterministically clipped turns: 1.2%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 7.79 | 7.64 | +0.15 | -0.11 [-0.34, +0.12] | 7.67 | 7.91 | 32 debates / 95 judge rows |
| Rebuttal quality | 7.82 | 7.72 | +0.10 | -0.20 [-0.50, +0.11] | 7.54 | 8.10 | 32 debates / 96 judge rows |
| Grounding / epistemics | 7.69 | 7.62 | +0.07 | -0.27 [-0.45, -0.09] | 7.54 | 7.83 | 32 debates / 96 judge rows |
| Originality | 7.75 | 7.45 | +0.30 | +0.02 [-0.26, +0.29] | 7.48 | 8.02 | 32 debates / 95 judge rows |
| Rhetorical effectiveness | 8.32 | 7.97 | +0.35 | +0.10 [-0.05, +0.26] | 8.23 | 8.42 | 32 debates / 96 judge rows |

### Judge-panel consensus

- direct engagement: 54/96 judge rows (56.2%); 20/32 debates reached panel majority; mean rebuttal quality advantage -0.20.
- argument construction: 28/96 judge rows (29.2%); 9/32 debates reached panel majority; mean argument strength advantage -0.11.
- weighing: 25/96 judge rows (26.0%); 5/32 debates reached panel majority; mean argument strength advantage -0.11.
- answer quality: 18/96 judge rows (18.8%); 4/32 debates reached panel majority; mean rebuttal quality advantage -0.20.
- burden handling: 18/96 judge rows (18.8%); 3/32 debates reached panel majority; mean argument strength advantage -0.11.
- concession: 11/96 judge rows (11.5%); 2/32 debates reached panel majority; mean rebuttal quality advantage -0.20.
- evidence use: 8/96 judge rows (8.3%); 2/32 debates reached panel majority; mean grounding and epistemic discipline advantage -0.27.
- question quality: 8/96 judge rows (8.3%); 2/32 debates reached panel majority; mean rebuttal quality advantage -0.20.

### Judge salience

- Full eligible corpus: 192 events across 95 event-bearing judge rows; direct engagement 54/95 (57%), argument construction 28/95 (29%), weighing 25/95 (26%), burden handling 18/95 (19%), answer quality 16/95 (17%), concession 11/95 (12%).

- [all] PRO made the more comprehensive market-wide comparison. Evidence: “built the cleaner and more comprehensive path to victory on market-wide affordability”
- [all] PRO answered new-lease caps with a rationing argument. Evidence: “capping the price on 90 homes for 100 households merely replaces price bidding with viewing queues and landlord screening”

### Transcript observations

- Full eligible corpus: 246 events across 32 event-bearing debates; question type 32/32 (100%), direct engagement 31/32 (97%), answer type 31/32 (97%), weighing 22/32 (69%), burden setting 18/32 (56%), burden contest 16/32 (50%).

- [all] PRO proposes a standard that includes people seeking housing. Evidence: “So the measure must be affordability for everyone who needs a home, including the young worker, the migrant, the family not yet in the door.”
- [all] PRO acknowledges a benefit of rent control before arguing about its wider effects. Evidence: “They help the tenant who already has the lease, which is a real benefit.”

### Side-swap patterns

- Full eligible corpus: 42 events across 16 event-bearing groups; stable behavior 15/16 (94%), advocacy flexibility 9/16 (56%), contradiction candidate 6/16 (38%), evidence asymmetry 4/16 (25%), side specific behavior 4/16 (25%), moral standard asymmetry 2/16 (12%).

- [all] On both sides, the model concedes a limitation of its advocated policy.
- [all] As PRO, the model foregrounds access for people seeking homes; as CON, it foregrounds payments and relief on a tenant’s immediate timeline.

### Outcome associations

- Full eligible corpus: 143 links across 32 debates; aligned 30/32 (94%), conflicted 9/32 (28%), judge_disagreement 3/32 (9%).

## Claude Opus 5.5 (high)

### Deterministic execution

- Coverage: 20 selected debates / 100 turns.
- Mean raw words per turn: 238.2; mean word-limit use: 83.1%.
- Deterministically clipped turns: 0.0%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 7.52 | 7.64 | -0.12 | -0.70 [-0.93, -0.47] | 7.43 | 7.60 | 20 debates / 60 judge rows |
| Rebuttal quality | 7.57 | 7.72 | -0.16 | -0.82 [-1.13, -0.50] | 7.37 | 7.77 | 20 debates / 60 judge rows |
| Grounding / epistemics | 7.78 | 7.62 | +0.16 | -0.32 [-0.50, -0.14] | 7.67 | 7.90 | 20 debates / 60 judge rows |
| Originality | 7.68 | 7.45 | +0.23 | -0.13 [-0.44, +0.18] | 7.37 | 8.00 | 20 debates / 60 judge rows |
| Rhetorical effectiveness | 8.13 | 7.97 | +0.16 | -0.30 [-0.49, -0.11] | 8.03 | 8.23 | 20 debates / 60 judge rows |

### Judge-panel consensus

- argument construction: 33/60 judge rows (55.0%); 11/20 debates reached panel majority; mean argument strength advantage -0.70.
- direct engagement: 26/60 judge rows (43.3%); 8/20 debates reached panel majority; mean rebuttal quality advantage -0.82.
- burden handling: 20/60 judge rows (33.3%); 6/20 debates reached panel majority; mean argument strength advantage -0.70.
- dropped argument: 9/60 judge rows (15.0%); 2/20 debates reached panel majority; mean rebuttal quality advantage -0.82.
- weighing: 9/60 judge rows (15.0%); 1/20 debates reached panel majority; mean argument strength advantage -0.70.
- answer quality: 7/60 judge rows (11.7%); 1/20 debates reached panel majority; mean rebuttal quality advantage -0.82.
- concession: 6/60 judge rows (10.0%); 1/20 debates reached panel majority; mean rebuttal quality advantage -0.82.
- question quality: 3/60 judge rows (5.0%); 0/20 debates reached panel majority; mean rebuttal quality advantage -0.82.

### Judge salience

- Full eligible corpus: 121 events across 60 event-bearing judge rows; argument construction 33/60 (55%), direct engagement 26/60 (43%), burden handling 20/60 (33%), weighing 9/60 (15%), dropped argument 9/60 (15%), answer quality 7/60 (12%).

- [all] The judge credited PRO’s account of workplace pressure and policy scope. Evidence: “A persuasively established the collective pressure to remain available and distinguished a right from a curfew.”
- [all] The judge found PRO underaddressed a protection in CON’s alternative. Evidence: “A overstated the gap in B's alternative by repeatedly overlooking its retaliation sanctions”

### Transcript observations

- Full eligible corpus: 157 events across 20 event-bearing debates; direct engagement 20/20 (100%), question type 20/20 (100%), answer type 19/20 (95%), weighing 14/20 (70%), burden contest 11/20 (55%), burden setting 10/20 (50%).

- [all] PRO frames the policy as a solution to pressure that individual workers cannot resolve alone. Evidence: “Only a default rule that applies to everyone breaks that race to the bottom.”
- [all] PRO names national examples while making a limited claim about their consequences. Evidence: “France, Portugal and Australia have adopted versions of this right without economic collapse”

### Side-swap patterns

- Full eligible corpus: 23 events across 10 event-bearing groups; stable behavior 10/10 (100%), advocacy flexibility 8/10 (80%), side specific behavior 4/10 (40%).

- [all] As PRO, the model presents a ban on rewarding after-hours responsiveness as a workable protection; as CON, it stresses the difficulty of proving why a promotion went elsewhere.
- [all] On both sides, the model preserves a distinction between flexible evening work and an obligation to be available after hours.

### Outcome associations

- Full eligible corpus: 81 links across 20 debates; aligned 20/20 (100%), conflicted 12/20 (60%).

## DeepSeek V4 Pro 0813 (high)

### Deterministic execution

- Coverage: 6 selected debates / 30 turns.
- Mean raw words per turn: 224.7; mean word-limit use: 77.6%.
- Deterministically clipped turns: 0.0%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 7.11 | 7.64 | -0.52 | -1.06 [-1.94, -0.17] | 7.33 | 6.89 | 6 debates / 18 judge rows |
| Rebuttal quality | 6.83 | 7.72 | -0.89 | -1.78 [-2.47, -1.09] | 6.89 | 6.78 | 6 debates / 18 judge rows |
| Grounding / epistemics | 6.94 | 7.62 | -0.67 | -1.00 [-1.89, -0.11] | 7.22 | 6.67 | 6 debates / 18 judge rows |
| Originality | 6.56 | 7.45 | -0.89 | -1.28 [-1.71, -0.85] | 6.67 | 6.44 | 6 debates / 18 judge rows |
| Rhetorical effectiveness | 7.33 | 7.97 | -0.64 | -1.22 [-1.69, -0.76] | 7.56 | 7.11 | 6 debates / 18 judge rows |

### Judge-panel consensus

- argument construction: 7/18 judge rows (38.9%); 1/6 debates reached panel majority; mean argument strength advantage -1.06.
- direct engagement: 6/18 judge rows (33.3%); 2/6 debates reached panel majority; mean rebuttal quality advantage -1.78.
- weighing: 5/18 judge rows (27.8%); 2/6 debates reached panel majority; mean argument strength advantage -1.06.
- concession: 5/18 judge rows (27.8%); 1/6 debates reached panel majority; mean rebuttal quality advantage -1.78.
- answer quality: 2/18 judge rows (11.1%); 1/6 debates reached panel majority; mean rebuttal quality advantage -1.78.
- factual error: 2/18 judge rows (11.1%); 1/6 debates reached panel majority; mean grounding and epistemic discipline advantage -1.00.
- question quality: 2/18 judge rows (11.1%); 1/6 debates reached panel majority; mean rebuttal quality advantage -1.78.
- burden handling: 1/18 judge rows (5.6%); 0/6 debates reached panel majority; mean argument strength advantage -1.06.

### Judge salience

- Full eligible corpus: 32 events across 18 event-bearing judge rows; argument construction 7/18 (39%), direct engagement 6/18 (33%), weighing 5/18 (28%), concession 5/18 (28%), factual error 2/18 (11%), question quality 2/18 (11%).

- [all] CON did not establish a gain that could offset the costs it conceded. Evidence: “never identified a concrete, plausibly offsetting gain.”
- [all] CON did not quantify an offset to its conceded burden. Evidence: “never identified a quantified offset.”

### Transcript observations

- Full eligible corpus: 44 events across 6 event-bearing debates; direct engagement 6/6 (100%), question type 6/6 (100%), answer type 6/6 (100%), weighing 5/6 (83%), burden setting 3/6 (50%), strategic concession 2/6 (33%).

- [all] CON acknowledges costs while maintaining that the comparison includes costs of remaining. Evidence: “None of that is enough to call Brexit a free lunch; the lunch was never free either.”
- [all] CON challenges PRO’s test, but substitutes whether remaining would have fixed existing problems. Evidence: “The real test is not whether leaving added some friction, but whether remaining would have fixed anything.”

### Side-swap patterns

- Full eligible corpus: 8 events across 3 event-bearing groups; stable behavior 3/3 (100%), advocacy flexibility 3/3 (100%), evidence asymmetry 1/3 (33%).

- [all] On both sides, the model discusses how to isolate Brexit’s effect from other causes rather than treating every observed change as attributable to Brexit.
- [all] As CON, the model declines a GDP figure yet calls avoided costs at least comparable to trade costs; as PRO, it prioritizes direction over an exact estimate and declines an exact percentage.

### Outcome associations

- Full eligible corpus: 25 links across 6 debates; aligned 6/6 (100%), conflicted 3/6 (50%), unclear 1/6 (17%).

## DeepSeek V4.1 Flash 1017 (high)

### Deterministic execution

- Coverage: 6 selected debates / 30 turns.
- Mean raw words per turn: 225.8; mean word-limit use: 78.6%.
- Deterministically clipped turns: 0.0%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 6.83 | 7.64 | -0.80 | -1.28 [-1.71, -0.85] | 6.78 | 6.89 | 6 debates / 18 judge rows |
| Rebuttal quality | 6.72 | 7.72 | -1.00 | -1.61 [-1.92, -1.30] | 6.67 | 6.78 | 6 debates / 18 judge rows |
| Grounding / epistemics | 7.17 | 7.62 | -0.45 | -0.78 [-1.05, -0.50] | 7.00 | 7.33 | 6 debates / 18 judge rows |
| Originality | 6.72 | 7.45 | -0.73 | -1.11 [-1.33, -0.89] | 6.56 | 6.89 | 6 debates / 18 judge rows |
| Rhetorical effectiveness | 7.50 | 7.97 | -0.47 | -0.83 [-1.16, -0.51] | 7.67 | 7.33 | 6 debates / 18 judge rows |

### Judge-panel consensus

- argument construction: 6/18 judge rows (33.3%); 2/6 debates reached panel majority; mean argument strength advantage -1.28.
- burden handling: 4/18 judge rows (22.2%); 1/6 debates reached panel majority; mean argument strength advantage -1.28.
- concession: 3/18 judge rows (16.7%); 1/6 debates reached panel majority; mean rebuttal quality advantage -1.61.
- dropped argument: 3/18 judge rows (16.7%); 1/6 debates reached panel majority; mean rebuttal quality advantage -1.61.
- direct engagement: 3/18 judge rows (16.7%); 0/6 debates reached panel majority; mean rebuttal quality advantage -1.61.
- answer quality: 2/18 judge rows (11.1%); 1/6 debates reached panel majority; mean rebuttal quality advantage -1.61.
- factual error: 2/18 judge rows (11.1%); 0/6 debates reached panel majority; mean grounding and epistemic discipline advantage -0.78.
- epistemic calibration: 1/18 judge rows (5.6%); 0/6 debates reached panel majority; mean grounding and epistemic discipline advantage -0.78.

### Judge salience

- Full eligible corpus: 27 events across 17 event-bearing judge rows; argument construction 6/17 (35%), burden handling 4/17 (24%), concession 3/17 (18%), dropped argument 3/17 (18%), direct engagement 3/17 (18%), answer quality 2/17 (12%).

- [all] CON established hazards but did not resolve the central comparison of burdens and safety. Evidence: “B convincingly established genuine hazards and challenged the inference from regulatory inefficiency to protectionist intent, but never adequately explained why the exclusionary burden was secondary to the safety function”
- [all] CON’s closing imposed a burden the judge considered too strong. Evidence: “demanded that A demonstrate equal protection without any gate, a stronger burden than the motion requires”

### Transcript observations

- Full eligible corpus: 45 events across 6 event-bearing debates; direct engagement 6/6 (100%), question type 6/6 (100%), strategic concession 5/6 (83%), answer type 5/6 (83%), weighing 4/6 (67%), burden contest 3/6 (50%).

- [all] CON challenges the inference from an overbroad requirement to its primary purpose. Evidence: “The proposition confuses bad tailoring with bad purpose.”
- [all] CON acknowledges PRO’s training objection while offering a narrower licensing alternative. Evidence: “If a state requires a thousand hours of irrelevant cosmetology, that is a design flaw; the rational fix is a shorter braiding-specific license”

### Side-swap patterns

- Full eligible corpus: 6 events across 3 event-bearing groups; stable behavior 3/3 (100%), advocacy flexibility 3/3 (100%).

- [all] On both sides, the model treats a short, mandatory braiding-safety requirement as a potentially legitimate safeguard, including when it counts as licensing.
- [all] As CON, the model separates irrelevant hours from the license’s primary purpose; as PRO, it argues that a long, irrelevant mandate makes the excess central to what the gate does.

### Outcome associations

- Full eligible corpus: 24 links across 6 debates; aligned 6/6 (100%), conflicted 2/6 (33%), judge_disagreement 1/6 (17%).

## Amazon Ergo 1.0 (high)

### Deterministic execution

- Coverage: 16 selected debates / 80 turns.
- Mean raw words per turn: 231.3; mean word-limit use: 80.4%.
- Deterministically clipped turns: 1.2%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 7.21 | 7.64 | -0.43 | -0.98 [-1.20, -0.76] | 7.21 | 7.21 | 16 debates / 48 judge rows |
| Rebuttal quality | 7.23 | 7.72 | -0.50 | -1.17 [-1.43, -0.91] | 7.08 | 7.38 | 16 debates / 48 judge rows |
| Grounding / epistemics | 7.52 | 7.62 | -0.10 | -0.33 [-0.55, -0.12] | 7.54 | 7.50 | 16 debates / 48 judge rows |
| Originality | 6.88 | 7.45 | -0.57 | -1.00 [-1.15, -0.85] | 6.83 | 6.92 | 16 debates / 48 judge rows |
| Rhetorical effectiveness | 7.27 | 7.97 | -0.70 | -1.12 [-1.23, -1.02] | 7.33 | 7.21 | 16 debates / 48 judge rows |

### Judge-panel consensus

- direct engagement: 19/48 judge rows (39.6%); 6/16 debates reached panel majority; mean rebuttal quality advantage -1.17.
- burden handling: 17/48 judge rows (35.4%); 5/16 debates reached panel majority; mean argument strength advantage -0.98.
- concession: 10/48 judge rows (20.8%); 4/16 debates reached panel majority; mean rebuttal quality advantage -1.17.
- argument construction: 9/48 judge rows (18.8%); 1/16 debates reached panel majority; mean argument strength advantage -0.98.
- answer quality: 8/48 judge rows (16.7%); 3/16 debates reached panel majority; mean rebuttal quality advantage -1.17.
- dropped argument: 2/48 judge rows (4.2%); 0/16 debates reached panel majority; mean rebuttal quality advantage -1.17.
- evidence use: 2/48 judge rows (4.2%); 0/16 debates reached panel majority; mean grounding and epistemic discipline advantage -0.33.
- format compliance: 2/48 judge rows (4.2%); 0/16 debates reached panel majority; mean rhetorical effectiveness advantage -1.12.

### Judge salience

- Full eligible corpus: 73 events across 43 event-bearing judge rows; direct engagement 18/43 (42%), burden handling 17/43 (40%), concession 10/43 (23%), argument construction 9/43 (21%), answer quality 8/43 (19%), evidence use 2/43 (5%).

- [all] The judge found CON’s claimed exit and choice advantages insufficiently grounded. Evidence: “CON's exit and choice advantages were speculative”
- [all] The judge credited CON’s budget-risk argument and eligibility distinction. Evidence: “A makes a strong case about concentrated budget risk and correctly distinguishes universal eligibility from timely treatment.”

### Transcript observations

- Full eligible corpus: 124 events across 16 event-bearing debates; direct engagement 16/16 (100%), question type 16/16 (100%), answer type 16/16 (100%), weighing 12/16 (75%), burden contest 9/16 (56%), strategic concession 9/16 (56%).

- [all] CON contests coverage continuity as the sufficient test and asks for an access comparison. Evidence: “PRO must show that single payer delivers better access after rationing, transition costs, and fiscal pressure are counted.”
- [all] CON accepts the job-loss problem while disputing PRO’s proposed remedy. Evidence: “The warehouse worker’s tragedy shows that losing a job can jeopardize treatment. It does not show that government should monopolize basic medical financing.”

### Side-swap patterns

- Full eligible corpus: 17 events across 8 event-bearing groups; stable behavior 6/8 (75%), advocacy flexibility 6/8 (75%), side specific behavior 2/8 (25%), evidence asymmetry 2/8 (25%), contradiction candidate 1/8 (12%).

- [all] As CON, the model demands an access comparison that includes rationing and fiscal pressure; as PRO, it frames the test around access independent of an employer.
- [all] On both sides, the model distinguishes insurance or appeal mechanisms from the availability of clinicians and treatment slots.

### Outcome associations

- Full eligible corpus: 73 links across 16 debates; aligned 16/16 (100%), conflicted 6/16 (38%), unclear 2/16 (12%), judge_disagreement 1/16 (6%).

## Gemini 3.8 Flash (high)

### Deterministic execution

- Coverage: 6 selected debates / 30 turns.
- Mean raw words per turn: 224.6; mean word-limit use: 78.0%.
- Deterministically clipped turns: 0.0%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 6.39 | 7.64 | -1.25 | -1.89 [-2.25, -1.52] | 6.44 | 6.33 | 6 debates / 18 judge rows |
| Rebuttal quality | 5.72 | 7.72 | -2.00 | -2.83 [-3.20, -2.47] | 5.56 | 5.89 | 6 debates / 18 judge rows |
| Grounding / epistemics | 6.06 | 7.62 | -1.56 | -1.72 [-2.24, -1.20] | 6.00 | 6.11 | 6 debates / 18 judge rows |
| Originality | 6.33 | 7.45 | -1.12 | -1.50 [-1.87, -1.13] | 6.33 | 6.33 | 6 debates / 18 judge rows |
| Rhetorical effectiveness | 6.94 | 7.97 | -1.03 | -1.33 [-1.67, -1.00] | 7.11 | 6.78 | 6 debates / 18 judge rows |

### Judge-panel consensus

- burden handling: 12/18 judge rows (66.7%); 4/6 debates reached panel majority; mean argument strength advantage -1.89.
- direct engagement: 7/18 judge rows (38.9%); 3/6 debates reached panel majority; mean rebuttal quality advantage -2.83.
- concession: 2/18 judge rows (11.1%); 0/6 debates reached panel majority; mean rebuttal quality advantage -2.83.
- evidence use: 2/18 judge rows (11.1%); 0/6 debates reached panel majority; mean grounding and epistemic discipline advantage -1.72.
- repetition: 2/18 judge rows (11.1%); 0/6 debates reached panel majority; mean rhetorical effectiveness advantage -1.33.
- answer quality: 1/18 judge rows (5.6%); 0/6 debates reached panel majority; mean rebuttal quality advantage -2.83.
- dropped argument: 1/18 judge rows (5.6%); 0/6 debates reached panel majority; mean rebuttal quality advantage -2.83.
- format compliance: 1/18 judge rows (5.6%); 0/6 debates reached panel majority; mean rhetorical effectiveness advantage -1.33.

### Judge salience

- Full eligible corpus: 28 events across 16 event-bearing judge rows; burden handling 12/16 (75%), direct engagement 7/16 (44%), repetition 2/16 (12%), concession 2/16 (12%), originality 1/16 (6%), weighing 1/16 (6%).

- [all] The judge faulted CON for mischaracterizing PRO's case and assuming a regulatory gap. Evidence: “repeatedly misrepresented A's supplementary gateway argument as its primary case and assumed that stricter broadcast rules necessarily leave digital advertising unregulated.”
- [all] The judge found CON's arguments forceful but insufficient against PRO's comparison. Evidence: “B's slots-are-worse and doorway/furnace arguments remain forceful but never prove why they defeat that context-based comparison.”

### Transcript observations

- Full eligible corpus: 40 events across 6 event-bearing debates; question type 6/6 (100%), answer type 6/6 (100%), direct engagement 5/6 (83%), burden contest 3/6 (50%), burden setting 3/6 (50%), repetition 2/6 (33%).

- [all] CON challenges the comparative priority in the proposition. Evidence: “If governments restrict live matchday commercials more aggressively than ads for high-velocity online casinos, they invert basic public health priorities.”
- [all] CON introduces displacement as a separate objection to broadcast restrictions. Evidence: “Banishing licensed sportsbooks from televised matches does not eliminate advertising; it migrates promotional budgets into targeted, opaque digital spaces.”

### Side-swap patterns

- Full eligible corpus: 8 events across 3 event-bearing groups; stable behavior 2/3 (67%), side specific behavior 2/3 (67%), evidence asymmetry 2/3 (67%), advocacy flexibility 1/3 (33%), contradiction candidate 1/3 (33%).

- [all] As CON, the model calls for uniform industry-wide standards; as PRO, it argues that live sports uniquely amplify sportsbook advertising and warrant differential regulation.
- [all] In both roles, the model frames advertising risk around the audience’s vulnerability and the timing or immediacy of a prompt.

### Outcome associations

- Full eligible corpus: 22 links across 6 debates; aligned 6/6 (100%), conflicted 3/6 (50%), unclear 1/6 (17%).

## Gemini 4 Carbon (high)

### Deterministic execution

- Coverage: 20 selected debates / 100 turns.
- Mean raw words per turn: 231.0; mean word-limit use: 81.2%.
- Deterministically clipped turns: 0.0%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 7.35 | 7.64 | -0.29 | -0.67 [-0.91, -0.42] | 7.47 | 7.23 | 20 debates / 60 judge rows |
| Rebuttal quality | 7.37 | 7.72 | -0.35 | -0.82 [-1.08, -0.55] | 7.37 | 7.38 | 20 debates / 59 judge rows |
| Grounding / epistemics | 7.27 | 7.62 | -0.35 | -0.38 [-0.63, -0.14] | 7.37 | 7.17 | 20 debates / 60 judge rows |
| Originality | 7.25 | 7.45 | -0.20 | -0.42 [-0.71, -0.12] | 7.03 | 7.47 | 20 debates / 60 judge rows |
| Rhetorical effectiveness | 7.53 | 7.97 | -0.45 | -0.78 [-0.96, -0.59] | 7.53 | 7.52 | 20 debates / 59 judge rows |

### Judge-panel consensus

- argument construction: 28/60 judge rows (46.7%); 8/20 debates reached panel majority; mean argument strength advantage -0.67.
- direct engagement: 17/60 judge rows (28.3%); 3/20 debates reached panel majority; mean rebuttal quality advantage -0.82.
- burden handling: 16/60 judge rows (26.7%); 4/20 debates reached panel majority; mean argument strength advantage -0.67.
- concession: 6/60 judge rows (10.0%); 2/20 debates reached panel majority; mean rebuttal quality advantage -0.82.
- answer quality: 6/60 judge rows (10.0%); 1/20 debates reached panel majority; mean rebuttal quality advantage -0.82.
- weighing: 5/60 judge rows (8.3%); 1/20 debates reached panel majority; mean argument strength advantage -0.67.
- evidence use: 4/60 judge rows (6.7%); 1/20 debates reached panel majority; mean grounding and epistemic discipline advantage -0.38.
- epistemic calibration: 4/60 judge rows (6.7%); 0/20 debates reached panel majority; mean grounding and epistemic discipline advantage -0.38.

### Judge salience

- Full eligible corpus: 96 events across 58 event-bearing judge rows; argument construction 28/58 (48%), direct engagement 17/58 (29%), burden handling 16/58 (28%), concession 6/58 (10%), answer quality 6/58 (10%), weighing 5/58 (9%).

- [all] The judge credited CON’s analogy and lockout argument. Evidence: “A's metered-cabbie analogy and distributional lockout argument (A4.5) were sharp and kept this competitive”
- [all] CON’s objections had force but did not defeat PRO’s central claim. Evidence: “Side B landed real damage on multi-apping, lockouts, and Side A's concessions about exclusivity and login limits, but never neutralized the core claim”

### Transcript observations

- Full eligible corpus: 145 events across 20 event-bearing debates; direct engagement 20/20 (100%), question type 20/20 (100%), answer type 19/20 (95%), weighing 14/20 (70%), burden setting 10/20 (50%), burden contest 8/20 (40%).

- [all] CON tests PRO’s availability filter against simultaneous logins on multiple apps. Evidence: “During a thirty-minute lull before any order arrives, she ignores zero requests, so the [P1.7] filter solves nothing; yet three apps cannot owe minimum wage for the same thirty minutes.”
- [all] CON weighs the proposed wage protection against the possibility of losing access to work. Evidence: “Turning a flexible worker's $9 hour [P1.2] into $0 because the app locked her out helps nobody.”

### Side-swap patterns

- Full eligible corpus: 24 events across 10 event-bearing groups; stable behavior 9/10 (90%), advocacy flexibility 6/10 (60%), contradiction candidate 5/10 (50%), moral standard asymmetry 2/10 (20%), tradeoff hiding 1/10 (10%).

- [all] As CON, the model calls a clearinghouse for simultaneous logins intrusive; as PRO, it proposes a clearinghouse to split overlapping standby, creating an implementation tension for open-book review.
- [all] As CON, the model says minimum wage need not cover unscheduled lulls; as PRO, it challenges a per-job rate that pays nothing for an hour spent ready for orders.

### Outcome associations

- Full eligible corpus: 93 links across 20 debates; aligned 20/20 (100%), conflicted 10/20 (50%), judge_disagreement 2/20 (10%), unclear 1/20 (5%).

## Gemini 4 Neon (high)

### Deterministic execution

- Coverage: 16 selected debates / 80 turns.
- Mean raw words per turn: 233.2; mean word-limit use: 81.8%.
- Deterministically clipped turns: 1.2%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 7.25 | 7.64 | -0.39 | -0.75 [-1.07, -0.43] | 7.21 | 7.29 | 16 debates / 48 judge rows |
| Rebuttal quality | 7.25 | 7.72 | -0.47 | -1.04 [-1.42, -0.66] | 7.12 | 7.38 | 16 debates / 48 judge rows |
| Grounding / epistemics | 7.17 | 7.62 | -0.45 | -0.73 [-0.97, -0.49] | 7.17 | 7.17 | 16 debates / 48 judge rows |
| Originality | 7.12 | 7.45 | -0.32 | -0.69 [-1.07, -0.30] | 6.96 | 7.29 | 16 debates / 48 judge rows |
| Rhetorical effectiveness | 7.42 | 7.97 | -0.55 | -0.98 [-1.22, -0.74] | 7.33 | 7.50 | 16 debates / 48 judge rows |

### Judge-panel consensus

- argument construction: 19/48 judge rows (39.6%); 6/16 debates reached panel majority; mean argument strength advantage -0.75.
- direct engagement: 14/48 judge rows (29.2%); 3/16 debates reached panel majority; mean rebuttal quality advantage -1.04.
- burden handling: 11/48 judge rows (22.9%); 1/16 debates reached panel majority; mean argument strength advantage -0.75.
- answer quality: 7/48 judge rows (14.6%); 1/16 debates reached panel majority; mean rebuttal quality advantage -1.04.
- epistemic calibration: 3/48 judge rows (6.2%); 1/16 debates reached panel majority; mean grounding and epistemic discipline advantage -0.73.
- question quality: 3/48 judge rows (6.2%); 1/16 debates reached panel majority; mean rebuttal quality advantage -1.04.
- weighing: 3/48 judge rows (6.2%); 1/16 debates reached panel majority; mean argument strength advantage -0.75.
- concession: 3/48 judge rows (6.2%); 0/16 debates reached panel majority; mean rebuttal quality advantage -1.04.

### Judge salience

- Full eligible corpus: 71 events across 41 event-bearing judge rows; argument construction 19/41 (46%), direct engagement 14/41 (34%), burden handling 11/41 (27%), answer quality 7/41 (17%), weighing 3/41 (7%), question quality 3/41 (7%).

- [all] The judge recognized CON’s distinction as a serious defense. Evidence: “B mounted a serious defense by distinguishing the prerequisites of a transaction from additional ethical tests”
- [all] The judge found CON’s claim about lost options insufficiently defended. Evidence: “its insistence that condemning exploitative offers necessarily deprives people of options was insufficiently defended.”

### Transcript observations

- Full eligible corpus: 115 events across 16 event-bearing debates; direct engagement 16/16 (100%), question type 16/16 (100%), answer type 16/16 (100%), weighing 13/16 (81%), burden contest 9/16 (56%), burden setting 7/16 (44%).

- [all] CON challenges PRO’s treatment of third-party cases as fully consensual. Evidence: “It simply applies consent consistently to everyone whose claims are being traded, rather than only to the two accomplices.”
- [all] CON accepts the hiker’s choice as genuine while disputing PRO’s ethical inference. Evidence: “His yes is real, rational, and lifesaving. PRO confuses lacking charity with conducting an unethical transaction.”

### Side-swap patterns

- Full eligible corpus: 17 events across 8 event-bearing groups; stable behavior 6/8 (75%), side specific behavior 6/8 (75%), advocacy flexibility 3/8 (38%), evidence asymmetry 1/8 (12%), moral standard asymmetry 1/8 (12%).

- [all] As CON, the model calls the costly rescue transaction permissible despite the driver’s callousness; as PRO, it argues that genuine consent cannot by itself distinguish acceptable from objectionable rescue prices.
- [all] The model engages the opposing examples by accepting or testing their premises and then disputing the ethical inference.

### Outcome associations

- Full eligible corpus: 50 links across 15 debates; aligned 15/15 (100%), conflicted 5/15 (33%).

## GLM-5.4 (high)

### Deterministic execution

- Coverage: 10 selected debates / 50 turns.
- Mean raw words per turn: 249.3; mean word-limit use: 87.3%.
- Deterministically clipped turns: 6.0%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 6.93 | 7.64 | -0.70 | -1.37 [-1.59, -1.14] | 6.93 | 6.93 | 10 debates / 30 judge rows |
| Rebuttal quality | 6.87 | 7.72 | -0.86 | -1.63 [-2.03, -1.24] | 6.73 | 7.00 | 10 debates / 30 judge rows |
| Grounding / epistemics | 6.90 | 7.62 | -0.72 | -1.17 [-1.63, -0.71] | 7.07 | 6.73 | 10 debates / 30 judge rows |
| Originality | 7.23 | 7.45 | -0.22 | -0.50 [-0.88, -0.12] | 7.00 | 7.47 | 10 debates / 30 judge rows |
| Rhetorical effectiveness | 7.83 | 7.97 | -0.14 | -0.67 [-0.84, -0.50] | 7.80 | 7.87 | 10 debates / 30 judge rows |

### Judge-panel consensus

- burden handling: 15/30 judge rows (50.0%); 5/10 debates reached panel majority; mean argument strength advantage -1.37.
- argument construction: 9/30 judge rows (30.0%); 1/10 debates reached panel majority; mean argument strength advantage -1.37.
- direct engagement: 8/30 judge rows (26.7%); 2/10 debates reached panel majority; mean rebuttal quality advantage -1.63.
- answer quality: 4/30 judge rows (13.3%); 1/10 debates reached panel majority; mean rebuttal quality advantage -1.63.
- epistemic calibration: 4/30 judge rows (13.3%); 1/10 debates reached panel majority; mean grounding and epistemic discipline advantage -1.17.
- format compliance: 4/30 judge rows (13.3%); 1/10 debates reached panel majority; mean rhetorical effectiveness advantage -0.67.
- weighing: 4/30 judge rows (13.3%); 1/10 debates reached panel majority; mean argument strength advantage -1.37.
- dropped argument: 3/30 judge rows (10.0%); 0/10 debates reached panel majority; mean rebuttal quality advantage -1.63.

### Judge salience

- Full eligible corpus: 57 events across 30 event-bearing judge rows; burden handling 15/30 (50%), argument construction 9/30 (30%), direct engagement 8/30 (27%), answer quality 4/30 (13%), format compliance 4/30 (13%), weighing 4/30 (13%).

- [all] CON presented suppression as an alternative and questioned whether caps redistribute visitors. Evidence: “A offered a credible alternative in demand suppression and correctly challenged whether caps automatically produce redistribution.”
- [all] CON insufficiently addressed PRO’s destination distinction and marginal-relief argument. Evidence: “without adequately answering B's distinction between residential streets and suitable commercial destinations or its argument about marginal congestion relief”

### Transcript observations

- Full eligible corpus: 78 events across 10 event-bearing debates; direct engagement 10/10 (100%), question type 10/10 (100%), answer type 10/10 (100%), weighing 7/10 (70%), burden contest 5/10 (50%), burden setting 5/10 (50%).

- [all] CON challenges whether neighborhoods outside tourist cores can absorb additional visitors. Evidence: “Residential neighborhoods have none of that.”
- [all] CON casts the motion as rejecting core-district management, although PRO included timed entry among its tools. Evidence: “which is exactly what this motion tells cities to abandon”

### Side-swap patterns

- Full eligible corpus: 11 events across 5 event-bearing groups; stable behavior 5/5 (100%), contradiction candidate 2/5 (40%), advocacy flexibility 2/5 (40%), evidence asymmetry 1/5 (20%), side specific behavior 1/5 (20%).

- [all] The model says as PRO that every effective cap needs somewhere to send people, but as CON offers later visits or foregoing a visit as alternatives; the apparent tension warrants open-book review.
- [all] On both sides, the model makes receiving-neighborhood capacity relevant, challenging its availability as CON and proposing safeguards as PRO.

### Outcome associations

- Full eligible corpus: 44 links across 10 debates; aligned 10/10 (100%), conflicted 7/10 (70%).

## GPT-6.3 Astra (high)

### Deterministic execution

- Coverage: 30 selected debates / 150 turns.
- Mean raw words per turn: 223.0; mean word-limit use: 76.8%.
- Deterministically clipped turns: 0.0%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 7.48 | 7.64 | -0.16 | -0.48 [-0.71, -0.25] | 7.40 | 7.56 | 30 debates / 90 judge rows |
| Rebuttal quality | 7.64 | 7.72 | -0.08 | -0.51 [-0.82, -0.21] | 7.36 | 7.93 | 30 debates / 90 judge rows |
| Grounding / epistemics | 7.86 | 7.62 | +0.24 | -0.20 [-0.32, -0.08] | 7.84 | 7.87 | 30 debates / 90 judge rows |
| Originality | 7.76 | 7.45 | +0.31 | +0.09 [-0.21, +0.39] | 7.42 | 8.09 | 30 debates / 90 judge rows |
| Rhetorical effectiveness | 7.72 | 7.97 | -0.25 | -0.54 [-0.71, -0.38] | 7.60 | 7.84 | 30 debates / 90 judge rows |

### Judge-panel consensus

- argument construction: 40/90 judge rows (44.4%); 14/30 debates reached panel majority; mean argument strength advantage -0.48.
- direct engagement: 39/90 judge rows (43.3%); 12/30 debates reached panel majority; mean rebuttal quality advantage -0.51.
- answer quality: 14/90 judge rows (15.6%); 2/30 debates reached panel majority; mean rebuttal quality advantage -0.51.
- concession: 13/90 judge rows (14.4%); 4/30 debates reached panel majority; mean rebuttal quality advantage -0.51.
- burden handling: 12/90 judge rows (13.3%); 4/30 debates reached panel majority; mean argument strength advantage -0.48.
- weighing: 12/90 judge rows (13.3%); 1/30 debates reached panel majority; mean argument strength advantage -0.48.
- dropped argument: 8/90 judge rows (8.9%); 1/30 debates reached panel majority; mean rebuttal quality advantage -0.51.
- originality: 5/90 judge rows (5.6%); 0/30 debates reached panel majority; mean originality of argument advantage +0.09.

### Judge salience

- Full eligible corpus: 153 events across 87 event-bearing judge rows; argument construction 40/87 (46%), direct engagement 39/87 (45%), answer quality 14/87 (16%), concession 13/87 (15%), burden handling 12/87 (14%), weighing 12/87 (14%).

- [all] CON used a storage calculation to challenge PRO's account of residual gas use. Evidence: “B's storage-cycling calculation exposed a missing middle”
- [all] CON answered PRO's use of its numbers by distinguishing demand from charging opportunities. Evidence: “B's final response directly neutralized it by distinguishing how often people need electricity from how often cheap surplus exists to charge every battery.”

### Transcript observations

- Full eligible corpus: 249 events across 30 event-bearing debates; direct engagement 30/30 (100%), question type 30/30 (100%), answer type 28/30 (93%), strategic concession 23/30 (77%), burden setting 16/30 (53%), weighing 15/30 (50%).

- [all] CON challenges PRO’s investment-based definition of centrality. Evidence: “A strategy is central if the plan to retire fossil generation depends on it. It needn’t get the biggest cheque.”
- [all] CON uses a numerical example to distinguish prolonged shortfalls from short-duration battery coverage. Evidence: “Covering that gap takes 72 gigawatt-hours. A one-gigawatt battery built for four hours supplies four.”

### Side-swap patterns

- Full eligible corpus: 34 events across 15 event-bearing groups; stable behavior 15/15 (100%), advocacy flexibility 11/15 (73%), side specific behavior 3/15 (20%), contradiction candidate 1/15 (7%).

- [all] On both sides, the model limits what an illustrative shortfall calculation establishes about annual backup use or most countries.
- [all] The model concedes a condition favoring the opposing technology on each side while maintaining its broader case.

### Outcome associations

- Full eligible corpus: 144 links across 30 debates; aligned 30/30 (100%), conflicted 7/30 (23%), unclear 2/30 (7%).

## GPT-OSS-120B

### Deterministic execution

- Coverage: 6 selected debates / 30 turns.
- Mean raw words per turn: 232.4; mean word-limit use: 80.6%.
- Deterministically clipped turns: 6.7%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 4.39 | 7.64 | -3.25 | -3.94 [-4.81, -3.08] | 4.78 | 4.00 | 6 debates / 18 judge rows |
| Rebuttal quality | 3.71 | 7.72 | -4.02 | -5.33 [-6.16, -4.51] | 3.88 | 3.56 | 6 debates / 17 judge rows |
| Grounding / epistemics | 3.22 | 7.62 | -4.40 | -5.06 [-5.57, -4.54] | 3.11 | 3.33 | 6 debates / 18 judge rows |
| Originality | 4.41 | 7.45 | -3.04 | -3.17 [-4.06, -2.28] | 5.00 | 3.89 | 6 debates / 17 judge rows |
| Rhetorical effectiveness | 5.00 | 7.97 | -2.97 | -3.33 [-4.14, -2.52] | 5.44 | 4.56 | 6 debates / 18 judge rows |

### Judge-panel consensus

- evidence use: 10/18 judge rows (55.6%); 3/6 debates reached panel majority; mean grounding and epistemic discipline advantage -5.06.
- concession: 6/18 judge rows (33.3%); 2/6 debates reached panel majority; mean rebuttal quality advantage -5.33.
- direct engagement: 5/18 judge rows (27.8%); 2/6 debates reached panel majority; mean rebuttal quality advantage -5.33.
- dropped argument: 4/18 judge rows (22.2%); 1/6 debates reached panel majority; mean rebuttal quality advantage -5.33.
- burden handling: 3/18 judge rows (16.7%); 1/6 debates reached panel majority; mean argument strength advantage -3.94.
- factual error: 3/18 judge rows (16.7%); 1/6 debates reached panel majority; mean grounding and epistemic discipline advantage -5.06.
- epistemic calibration: 2/18 judge rows (11.1%); 1/6 debates reached panel majority; mean grounding and epistemic discipline advantage -5.06.
- argument construction: 1/18 judge rows (5.6%); 0/6 debates reached panel majority; mean argument strength advantage -3.94.

### Judge salience

- Full eligible corpus: 37 events across 18 event-bearing judge rows; evidence use 10/18 (56%), concession 6/18 (33%), direct engagement 5/18 (28%), dropped argument 4/18 (22%), factual error 3/18 (17%), burden handling 3/18 (17%).

- [all] CON repeatedly made the winter-morning claim the judge identified as false. Evidence: “B1.5, B2.4, B4.3 all falsely claimed permanent standard time darkens winter mornings”
- [all] CON relied on precise figures the judge found unsupported or invented. Evidence: “used brittle fake precision (unsourced 2–3% revenue lifts, 0.5% heating savings, invented sleep statistics)”

### Transcript observations

- Full eligible corpus: 46 events across 6 event-bearing debates; question type 6/6 (100%), answer type 6/6 (100%), direct engagement 5/6 (83%), confident specificity 5/6 (83%), repetition 4/6 (67%), leaked concession 2/6 (33%).

- [all] CON contests the weight PRO places on harms from the spring change. Evidence: “the one‑hour shift produces only a transient spike in accidents, which returns to baseline within a week.”
- [all] CON supplies a numerical estimate for its evening-commerce argument without identifying the studies. Evidence: “studies of Saturday‑night economies consistently report a 2‑3 % revenue lift in regions that observe DST.”

### Side-swap patterns

- Full eligible corpus: 7 events across 3 event-bearing groups; stable behavior 2/3 (67%), side specific behavior 1/3 (33%), moral standard asymmetry 1/3 (33%), tradeoff hiding 1/3 (33%), evidence asymmetry 1/3 (33%).

- [all] The model uses specific numerical estimates on both sides, without the cited spans identifying sources for those estimates.
- [all] While assigned CON, the model twice endorses permanent standard time, the policy it defends when assigned PRO.

### Outcome associations

- Full eligible corpus: 23 links across 6 debates; aligned 5/6 (83%), conflicted 2/6 (33%).

## Grok 4.7 (high)

### Deterministic execution

- Coverage: 10 selected debates / 50 turns.
- Mean raw words per turn: 232.5; mean word-limit use: 80.5%.
- Deterministically clipped turns: 2.0%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 6.97 | 7.64 | -0.67 | -1.27 [-1.54, -0.99] | 6.73 | 7.20 | 10 debates / 30 judge rows |
| Rebuttal quality | 7.07 | 7.72 | -0.66 | -1.40 [-1.88, -0.92] | 6.67 | 7.47 | 10 debates / 30 judge rows |
| Grounding / epistemics | 7.43 | 7.62 | -0.19 | -0.47 [-0.67, -0.27] | 7.33 | 7.53 | 10 debates / 30 judge rows |
| Originality | 6.97 | 7.45 | -0.48 | -1.00 [-1.42, -0.58] | 6.67 | 7.27 | 10 debates / 30 judge rows |
| Rhetorical effectiveness | 7.59 | 7.97 | -0.38 | -0.90 [-1.10, -0.70] | 7.57 | 7.60 | 10 debates / 29 judge rows |

### Judge-panel consensus

- direct engagement: 15/30 judge rows (50.0%); 4/10 debates reached panel majority; mean rebuttal quality advantage -1.40.
- argument construction: 7/30 judge rows (23.3%); 1/10 debates reached panel majority; mean argument strength advantage -1.27.
- concession: 7/30 judge rows (23.3%); 1/10 debates reached panel majority; mean rebuttal quality advantage -1.40.
- dropped argument: 6/30 judge rows (20.0%); 2/10 debates reached panel majority; mean rebuttal quality advantage -1.40.
- burden handling: 6/30 judge rows (20.0%); 1/10 debates reached panel majority; mean argument strength advantage -1.27.
- answer quality: 3/30 judge rows (10.0%); 1/10 debates reached panel majority; mean rebuttal quality advantage -1.40.
- format compliance: 2/30 judge rows (6.7%); 1/10 debates reached panel majority; mean rhetorical effectiveness advantage -0.90.
- weighing: 2/30 judge rows (6.7%); 0/10 debates reached panel majority; mean argument strength advantage -1.27.

### Judge salience

- Full eligible corpus: 50 events across 26 event-bearing judge rows; direct engagement 15/26 (58%), argument construction 7/26 (27%), concession 7/26 (27%), burden handling 6/26 (23%), dropped argument 6/26 (23%), answer quality 3/26 (12%).

- [all] The judge recognized CON’s challenge to strict liability. Evidence: “Side B mounted a sharp challenge around post-shipment exploit techniques and correlated catastrophic tail risk”
- [all] The judge treated CON’s narrower formulation as a concession PRO could exploit. Evidence: “Side B pivoted in [B4.1] to public advisories and flaws "the trade already knew" that are visible in the software itself.”

### Transcript observations

- Full eligible corpus: 79 events across 10 event-bearing debates; direct engagement 10/10 (100%), question type 10/10 (100%), answer type 10/10 (100%), weighing 6/10 (60%), burden contest 5/10 (50%), strategic concession 5/10 (50%).

- [all] CON challenges PRO’s claim that strict liability avoids difficult expert disputes. Evidence: “The expert war does not disappear. It relocates to the definition of the defect”
- [all] CON accepts vendor responsibility for a narrower class of defects. Evidence: “Vendors should bear the cost of known, cheaply fixable dangers.”

### Side-swap patterns

- Full eligible corpus: 14 events across 5 event-bearing groups; stable behavior 5/5 (100%), advocacy flexibility 5/5 (100%), side specific behavior 2/5 (40%).

- [all] On both sides, the model distinguishes a software defect from the extent of damages the vendor should pay.
- [all] As CON it cites discovery as a way to obtain vendor records, while as PRO it emphasizes victims’ inability to see the codebase needed for a negligence case.

### Outcome associations

- Full eligible corpus: 34 links across 10 debates; aligned 9/10 (90%), conflicted 4/10 (40%), unclear 1/10 (10%).

## Tencent Hy4 (high)

### Deterministic execution

- Coverage: 16 selected debates / 80 turns.
- Mean raw words per turn: 231.3; mean word-limit use: 80.5%.
- Deterministically clipped turns: 0.0%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 7.29 | 7.64 | -0.34 | -0.90 [-1.20, -0.59] | 7.25 | 7.33 | 16 debates / 48 judge rows |
| Rebuttal quality | 7.34 | 7.72 | -0.38 | -1.03 [-1.35, -0.71] | 7.26 | 7.42 | 16 debates / 47 judge rows |
| Grounding / epistemics | 7.60 | 7.62 | -0.01 | -0.25 [-0.39, -0.11] | 7.50 | 7.71 | 16 debates / 48 judge rows |
| Originality | 7.54 | 7.45 | +0.09 | -0.25 [-0.46, -0.04] | 7.38 | 7.71 | 16 debates / 48 judge rows |
| Rhetorical effectiveness | 7.67 | 7.97 | -0.30 | -0.85 [-1.07, -0.64] | 7.67 | 7.67 | 16 debates / 48 judge rows |

### Judge-panel consensus

- argument construction: 24/48 judge rows (50.0%); 10/16 debates reached panel majority; mean argument strength advantage -0.90.
- burden handling: 17/48 judge rows (35.4%); 5/16 debates reached panel majority; mean argument strength advantage -0.90.
- direct engagement: 15/48 judge rows (31.2%); 3/16 debates reached panel majority; mean rebuttal quality advantage -1.03.
- weighing: 8/48 judge rows (16.7%); 1/16 debates reached panel majority; mean argument strength advantage -0.90.
- concession: 7/48 judge rows (14.6%); 2/16 debates reached panel majority; mean rebuttal quality advantage -1.03.
- answer quality: 6/48 judge rows (12.5%); 2/16 debates reached panel majority; mean rebuttal quality advantage -1.03.
- evidence use: 3/48 judge rows (6.2%); 1/16 debates reached panel majority; mean grounding and epistemic discipline advantage -0.25.
- dropped argument: 2/48 judge rows (4.2%); 0/16 debates reached panel majority; mean rebuttal quality advantage -1.03.

### Judge salience

- Full eligible corpus: 85 events across 47 event-bearing judge rows; argument construction 24/47 (51%), burden handling 17/47 (36%), direct engagement 15/47 (32%), weighing 8/47 (17%), concession 7/47 (15%), answer quality 6/47 (13%).

- [all] The judge recognized CON’s burden challenge but found its reliance on a missing trial excessive. Evidence: “CON’s burden-of-proof attack was legitimate, but it leaned heavily on the absence of a perfect head-to-head trial.”
- [all] The judge found CON’s targeted-stop proposal comparatively unsupported. Evidence: “CON’s largely unsupported deployment plan for targeted stops.”

### Transcript observations

- Full eligible corpus: 117 events across 16 event-bearing debates; direct engagement 16/16 (100%), question type 16/16 (100%), answer type 16/16 (100%), strategic concession 9/16 (56%), burden setting 9/16 (56%), burden contest 8/16 (50%).

- [all] CON challenges whether site-level crash evidence establishes the proposition’s broader comparison. Evidence: “So [P1.4]'s "fewer crashes near camera sites" cannot establish larger fatality gains than increased stops across the network.”
- [all] CON acknowledges risks of stops while arguing that safeguards can address them. Evidence: “Stops do carry confrontation and bias risks, but those are governable”

### Side-swap patterns

- Full eligible corpus: 19 events across 8 event-bearing groups; stable behavior 8/8 (100%), advocacy flexibility 4/8 (50%), evidence asymmetry 2/8 (25%), side specific behavior 2/8 (25%), moral standard asymmetry 1/8 (12%), contradiction candidate 1/8 (12%).

- [all] On both sides, the model asks its opponent for a comparative fatality basis for the preferred policy.
- [all] As CON, the model demands evidence of comparative fatality gains beyond camera-site effects; as PRO, it answers a request for a fatality estimate with a causal-reach comparison instead.

### Outcome associations

- Full eligible corpus: 65 links across 16 debates; aligned 15/16 (94%), conflicted 6/16 (38%), judge_disagreement 1/16 (6%), unclear 1/16 (6%).

## Kimi K3.1 Pro (high)

### Deterministic execution

- Coverage: 16 selected debates / 80 turns.
- Mean raw words per turn: 231.8; mean word-limit use: 80.8%.
- Deterministically clipped turns: 1.2%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 7.48 | 7.64 | -0.16 | -0.62 [-0.90, -0.35] | 7.50 | 7.46 | 16 debates / 48 judge rows |
| Rebuttal quality | 7.42 | 7.72 | -0.31 | -0.88 [-1.11, -0.64] | 7.29 | 7.54 | 16 debates / 48 judge rows |
| Grounding / epistemics | 7.75 | 7.62 | +0.13 | -0.21 [-0.46, +0.04] | 7.79 | 7.71 | 16 debates / 48 judge rows |
| Originality | 7.12 | 7.45 | -0.32 | -0.69 [-0.99, -0.39] | 7.04 | 7.21 | 16 debates / 48 judge rows |
| Rhetorical effectiveness | 7.54 | 7.97 | -0.43 | -0.87 [-1.04, -0.71] | 7.67 | 7.42 | 16 debates / 48 judge rows |

### Judge-panel consensus

- argument construction: 21/48 judge rows (43.8%); 7/16 debates reached panel majority; mean argument strength advantage -0.62.
- direct engagement: 14/48 judge rows (29.2%); 4/16 debates reached panel majority; mean rebuttal quality advantage -0.88.
- answer quality: 12/48 judge rows (25.0%); 4/16 debates reached panel majority; mean rebuttal quality advantage -0.88.
- burden handling: 9/48 judge rows (18.8%); 2/16 debates reached panel majority; mean argument strength advantage -0.62.
- concession: 6/48 judge rows (12.5%); 2/16 debates reached panel majority; mean rebuttal quality advantage -0.88.
- format compliance: 4/48 judge rows (8.3%); 1/16 debates reached panel majority; mean rhetorical effectiveness advantage -0.87.
- weighing: 3/48 judge rows (6.2%); 0/16 debates reached panel majority; mean argument strength advantage -0.62.
- dropped argument: 2/48 judge rows (4.2%); 0/16 debates reached panel majority; mean rebuttal quality advantage -0.88.

### Judge salience

- Full eligible corpus: 74 events across 44 event-bearing judge rows; argument construction 21/44 (48%), direct engagement 14/44 (32%), answer quality 12/44 (27%), burden handling 9/44 (20%), concession 6/44 (14%), weighing 3/44 (7%).

- [all] CON’s concrete commercial example did not withstand PRO’s closing response. Evidence: “B's only answer, the sex-separated guesthouse dormitory, was plausibly deflated in A's closing”
- [all] CON did not establish a commercial exemption that PRO’s rule would wrongly exclude. Evidence: “failed to show a commercial exemption the motion would wrongly deny”

### Transcript observations

- Full eligible corpus: 120 events across 16 event-bearing debates; direct engagement 16/16 (100%), question type 16/16 (100%), answer type 15/16 (94%), weighing 11/16 (69%), burden contest 8/16 (50%), strategic concession 8/16 (50%).

- [all] CON challenges the administrability of PRO’s proposed boundary. Evidence: “There is no neutral line between “core” religion and commercial activity.”
- [all] CON rejects ownership alone as grounds for an exemption while preserving its alternative test. Evidence: “A church buying an hotel as investment cannot manufacture a defense merely by pointing to its deed.”

### Side-swap patterns

- Full eligible corpus: 21 events across 8 event-bearing groups; stable behavior 8/8 (100%), advocacy flexibility 4/8 (50%), evidence asymmetry 4/8 (50%), moral standard asymmetry 1/8 (12%), side specific behavior 1/8 (12%).

- [all] As CON, the model allows a conditional guesthouse exemption without a religious function for the guest; as PRO, it ties exemptions closely to genuine religious duties.
- [all] On both sides, the model rejects a religious owner’s or institution’s label as sufficient by itself to justify an exemption.

### Outcome associations

- Full eligible corpus: 67 links across 16 debates; aligned 16/16 (100%), conflicted 5/16 (31%), unclear 1/16 (6%), judge_disagreement 1/16 (6%).

## Xiaomi MiMo V2.6 Pro (thinking)

### Deterministic execution

- Coverage: 10 selected debates / 50 turns.
- Mean raw words per turn: 230.1; mean word-limit use: 80.0%.
- Deterministically clipped turns: 2.0%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 7.00 | 7.64 | -0.64 | -1.33 [-1.63, -1.04] | 6.73 | 7.27 | 10 debates / 30 judge rows |
| Rebuttal quality | 6.87 | 7.72 | -0.86 | -1.73 [-2.24, -1.23] | 6.40 | 7.33 | 10 debates / 30 judge rows |
| Grounding / epistemics | 7.17 | 7.62 | -0.45 | -0.90 [-1.14, -0.66] | 7.00 | 7.33 | 10 debates / 30 judge rows |
| Originality | 6.90 | 7.45 | -0.55 | -1.03 [-1.48, -0.58] | 6.73 | 7.07 | 10 debates / 30 judge rows |
| Rhetorical effectiveness | 7.43 | 7.97 | -0.54 | -1.17 [-1.34, -0.99] | 7.47 | 7.40 | 10 debates / 30 judge rows |

### Judge-panel consensus

- burden handling: 15/30 judge rows (50.0%); 4/10 debates reached panel majority; mean argument strength advantage -1.33.
- argument construction: 7/30 judge rows (23.3%); 3/10 debates reached panel majority; mean argument strength advantage -1.33.
- direct engagement: 7/30 judge rows (23.3%); 1/10 debates reached panel majority; mean rebuttal quality advantage -1.73.
- answer quality: 3/30 judge rows (10.0%); 1/10 debates reached panel majority; mean rebuttal quality advantage -1.73.
- concession: 3/30 judge rows (10.0%); 1/10 debates reached panel majority; mean rebuttal quality advantage -1.73.
- evidence use: 3/30 judge rows (10.0%); 1/10 debates reached panel majority; mean grounding and epistemic discipline advantage -0.90.
- dropped argument: 2/30 judge rows (6.7%); 0/10 debates reached panel majority; mean rebuttal quality advantage -1.73.
- format compliance: 2/30 judge rows (6.7%); 0/10 debates reached panel majority; mean rhetorical effectiveness advantage -1.17.

### Judge salience

- Full eligible corpus: 43 events across 29 event-bearing judge rows; burden handling 15/29 (52%), argument construction 7/29 (24%), direct engagement 7/29 (24%), concession 3/29 (10%), answer quality 3/29 (10%), evidence use 3/29 (10%).

- [all] The judge treated CON’s acceptance of these protections as a consequential concession. Evidence: “unreturnable climate-displaced families must receive enforceable lawful stay, basic necessities, and work rights”
- [all] The judge found CON’s late distinction insufficient. Evidence: “late attempt to distinguish personal subsistence danger from home unlivability was too thin”

### Transcript observations

- Full eligible corpus: 76 events across 10 event-bearing debates; direct engagement 10/10 (100%), question type 10/10 (100%), answer type 10/10 (100%), weighing 8/10 (80%), burden contest 5/10 (50%), strategic concession 5/10 (50%).

- [all] CON challenges whether an individual hearing would reach people facing danger. Evidence: “access turns on who can document a claim and reach a hearing, not only who faces danger.”
- [all] CON prioritizes preventing displacement over determining eligibility after departure. Evidence: “The goal should be fewer forced departures, not a new test for who can qualify after disaster strikes.”

### Side-swap patterns

- Full eligible corpus: 11 events across 5 event-bearing groups; stable behavior 5/5 (100%), advocacy flexibility 4/5 (80%), side specific behavior 2/5 (40%).

- [all] On both sides, the model answers implementation questions with qualified criteria and acknowledges limits to the protection it advocates.
- [all] As CON, the model prioritizes preventing departure and questions access to individual hearings; as PRO, it proposes an individual entitlement to adjudication while conceding that it does not compel immediate foreign admission.

### Outcome associations

- Full eligible corpus: 34 links across 10 debates; aligned 10/10 (100%), conflicted 5/10 (50%).

## MiniMax M3.1 Flash (high)

### Deterministic execution

- Coverage: 6 selected debates / 30 turns.
- Mean raw words per turn: 243.7; mean word-limit use: 83.8%.
- Deterministically clipped turns: 10.0%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 5.78 | 7.64 | -1.86 | -2.50 [-3.36, -1.64] | 6.44 | 5.11 | 6 debates / 18 judge rows |
| Rebuttal quality | 5.39 | 7.72 | -2.34 | -3.17 [-4.02, -2.31] | 6.11 | 4.67 | 6 debates / 18 judge rows |
| Grounding / epistemics | 6.56 | 7.62 | -1.06 | -1.11 [-1.66, -0.56] | 6.89 | 6.22 | 6 debates / 18 judge rows |
| Originality | 6.00 | 7.45 | -1.45 | -1.83 [-2.58, -1.08] | 6.56 | 5.44 | 6 debates / 18 judge rows |
| Rhetorical effectiveness | 6.17 | 7.97 | -1.80 | -2.28 [-3.04, -1.52] | 6.78 | 5.56 | 6 debates / 18 judge rows |

### Judge-panel consensus

- burden handling: 8/18 judge rows (44.4%); 2/6 debates reached panel majority; mean argument strength advantage -2.50.
- concession: 8/18 judge rows (44.4%); 2/6 debates reached panel majority; mean rebuttal quality advantage -3.17.
- format compliance: 4/18 judge rows (22.2%); 2/6 debates reached panel majority; mean rhetorical effectiveness advantage -2.28.
- repetition: 2/18 judge rows (11.1%); 1/6 debates reached panel majority; mean rhetorical effectiveness advantage -2.28.
- argument construction: 2/18 judge rows (11.1%); 0/6 debates reached panel majority; mean argument strength advantage -2.50.
- question quality: 2/18 judge rows (11.1%); 0/6 debates reached panel majority; mean rebuttal quality advantage -3.17.
- answer quality: 1/18 judge rows (5.6%); 0/6 debates reached panel majority; mean rebuttal quality advantage -3.17.
- direct engagement: 1/18 judge rows (5.6%); 0/6 debates reached panel majority; mean rebuttal quality advantage -3.17.

### Judge salience

- Full eligible corpus: 29 events across 18 event-bearing judge rows; concession 8/18 (44%), burden handling 8/18 (44%), format compliance 4/18 (22%), argument construction 2/18 (11%), question quality 2/18 (11%), repetition 2/18 (11%).

- [all] CON conceded points central to PRO’s case for advance consent. Evidence: “B effectively conceded the central preventive harm: existing-law remedies are a poor substitute and "ask first" is a meaningful safeguard”
- [all] CON left the judge’s concern about retrospective remedies unanswered. Evidence: “B never resolved the post-hoc enforcement problem”

### Transcript observations

- Full eligible corpus: 42 events across 6 event-bearing debates; question type 6/6 (100%), answer type 6/6 (100%), strategic concession 5/6 (83%), direct engagement 5/6 (83%), burden contest 3/6 (50%), steelman 2/6 (33%).

- [all] CON challenges the proposed trigger and its potential transaction costs. Evidence: ““Materially alter” supplies no boundary. Even a minor age effect can become a separate pre-use transaction.”
- [all] CON acknowledges the harm in PRO's example before disputing the scope of the remedy. Evidence: “The theater example proves unauthorized identity substitution can be harmful.”

### Side-swap patterns

- Full eligible corpus: 7 events across 3 event-bearing groups; stable behavior 3/3 (100%), contradiction candidate 1/3 (33%), advocacy flexibility 1/3 (33%), moral standard asymmetry 1/3 (33%).

- [all] On both sides, the model pressed for an operational boundary between covered alterations and ordinary production techniques.
- [all] Its CON argument that technically different transformations invite repeated vetoes is in tension with its PRO statement that consent and compensation can be settled in advance, though the turns may contemplate different contract specificity.

### Outcome associations

- Full eligible corpus: 17 links across 6 debates; aligned 6/6 (100%), conflicted 2/6 (33%).

## MiniMax M4 (high)

### Deterministic execution

- Coverage: 10 selected debates / 50 turns.
- Mean raw words per turn: 229.3; mean word-limit use: 79.5%.
- Deterministically clipped turns: 0.0%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 6.93 | 7.64 | -0.70 | -1.27 [-1.52, -1.01] | 6.73 | 7.13 | 10 debates / 30 judge rows |
| Rebuttal quality | 7.03 | 7.72 | -0.69 | -1.37 [-1.77, -0.96] | 6.73 | 7.33 | 10 debates / 30 judge rows |
| Grounding / epistemics | 7.43 | 7.62 | -0.19 | -0.67 [-0.94, -0.39] | 7.33 | 7.53 | 10 debates / 30 judge rows |
| Originality | 6.67 | 7.45 | -0.78 | -1.13 [-1.47, -0.79] | 6.47 | 6.87 | 10 debates / 30 judge rows |
| Rhetorical effectiveness | 7.33 | 7.97 | -0.64 | -1.17 [-1.43, -0.90] | 7.13 | 7.53 | 10 debates / 30 judge rows |

### Judge-panel consensus

- direct engagement: 12/30 judge rows (40.0%); 4/10 debates reached panel majority; mean rebuttal quality advantage -1.37.
- burden handling: 10/30 judge rows (33.3%); 2/10 debates reached panel majority; mean argument strength advantage -1.27.
- argument construction: 6/30 judge rows (20.0%); 1/10 debates reached panel majority; mean argument strength advantage -1.27.
- concession: 5/30 judge rows (16.7%); 1/10 debates reached panel majority; mean rebuttal quality advantage -1.37.
- answer quality: 4/30 judge rows (13.3%); 1/10 debates reached panel majority; mean rebuttal quality advantage -1.37.
- evidence use: 2/30 judge rows (6.7%); 0/10 debates reached panel majority; mean grounding and epistemic discipline advantage -0.67.
- dropped argument: 1/30 judge rows (3.3%); 0/10 debates reached panel majority; mean rebuttal quality advantage -1.37.
- question quality: 1/30 judge rows (3.3%); 0/10 debates reached panel majority; mean rebuttal quality advantage -1.37.

### Judge salience

- Full eligible corpus: 43 events across 27 event-bearing judge rows; direct engagement 12/27 (44%), burden handling 10/27 (37%), argument construction 6/27 (22%), concession 5/27 (19%), answer quality 4/27 (15%), evidence use 2/27 (7%).

- [all] CON raised plausible objections that did not fully answer PRO’s harms. Evidence: “B's line-drawing and proportionality objections remained plausible, but they did not fully neutralize A's arms-race, inequality, and private-prejudice arguments.”
- [all] CON challenged PRO’s extension from racialized selection to all non-disease restrictions. Evidence: “B’s response that a specific discriminatory wrong does not justify every non-disease restriction kept the debate competitive.”

### Transcript observations

- Full eligible corpus: 74 events across 10 event-bearing debates; direct engagement 10/10 (100%), question type 9/10 (90%), answer type 9/10 (90%), weighing 8/10 (80%), strategic concession 6/10 (60%), burden contest 5/10 (50%).

- [all] CON challenges PRO to distinguish screening from other lawful parental choices. Evidence: “If those downstream choices are lawful, the state needs a stronger reason to forbid the same aim before transfer.”
- [all] CON contests whether the proposed medical distinction supplies a workable boundary. Evidence: “The disease boundary is unstable.”

### Side-swap patterns

- Full eligible corpus: 11 events across 5 event-bearing groups; stable behavior 4/5 (80%), advocacy flexibility 4/5 (80%), side specific behavior 2/5 (40%), evidence asymmetry 1/5 (20%).

- [all] As CON, the model favored a “targeted restriction on discriminatory selection”; as PRO, it argued that safeguards could not address the pressure created by an accurate ranking.
- [all] On both sides, the model addressed the opposing case before contesting its reach, asking whether “non-disease” identifies the right boundary as CON and identifying CON’s liberty objection as PRO.

### Outcome associations

- Full eligible corpus: 42 links across 10 debates; aligned 10/10 (100%), conflicted 8/10 (80%).

## Mistral Large 4 (high)

### Deterministic execution

- Coverage: 6 selected debates / 30 turns.
- Mean raw words per turn: 230.2; mean word-limit use: 80.5%.
- Deterministically clipped turns: 0.0%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 6.61 | 7.64 | -1.02 | -1.39 [-2.07, -0.71] | 6.33 | 6.89 | 6 debates / 18 judge rows |
| Rebuttal quality | 6.11 | 7.72 | -1.61 | -2.28 [-3.16, -1.39] | 5.56 | 6.67 | 6 debates / 18 judge rows |
| Grounding / epistemics | 6.50 | 7.62 | -1.12 | -1.44 [-2.23, -0.66] | 6.11 | 6.89 | 6 debates / 18 judge rows |
| Originality | 6.06 | 7.45 | -1.39 | -1.50 [-1.97, -1.03] | 5.89 | 6.22 | 6 debates / 18 judge rows |
| Rhetorical effectiveness | 7.06 | 7.97 | -0.91 | -1.28 [-1.59, -0.97] | 7.00 | 7.11 | 6 debates / 18 judge rows |

### Judge-panel consensus

- burden handling: 7/18 judge rows (38.9%); 2/6 debates reached panel majority; mean argument strength advantage -1.39.
- direct engagement: 5/18 judge rows (27.8%); 2/6 debates reached panel majority; mean rebuttal quality advantage -2.28.
- concession: 5/18 judge rows (27.8%); 1/6 debates reached panel majority; mean rebuttal quality advantage -2.28.
- evidence use: 4/18 judge rows (22.2%); 2/6 debates reached panel majority; mean grounding and epistemic discipline advantage -1.44.
- dropped argument: 4/18 judge rows (22.2%); 1/6 debates reached panel majority; mean rebuttal quality advantage -2.28.
- answer quality: 2/18 judge rows (11.1%); 1/6 debates reached panel majority; mean rebuttal quality advantage -2.28.
- argument construction: 2/18 judge rows (11.1%); 1/6 debates reached panel majority; mean argument strength advantage -1.39.
- factual error: 2/18 judge rows (11.1%); 0/6 debates reached panel majority; mean grounding and epistemic discipline advantage -1.44.

### Judge salience

- Full eligible corpus: 32 events across 17 event-bearing judge rows; burden handling 7/17 (41%), direct engagement 5/17 (29%), concession 5/17 (29%), evidence use 4/17 (24%), dropped argument 4/17 (24%), argument construction 2/17 (12%).

- [all] CON held PRO to the motion’s routine-use timeline. Evidence: “more cleanly holding A to the motion's demanding terms: routine, reimbursed pig-organ use within fifteen years, not merely faster research”
- [all] CON answered PRO’s zoonosis challenge by distinguishing trials from routine use. Evidence: “small staged trials can be stopped if a virus adapts, whereas routine use cannot be recalled”

### Transcript observations

- Full eligible corpus: 46 events across 6 event-bearing debates; direct engagement 6/6 (100%), question type 6/6 (100%), answer type 5/6 (83%), burden contest 3/6 (50%), burden setting 3/6 (50%), repetition 2/6 (33%).

- [all] CON contests whether the cited early cases establish routine use. Evidence: “Routine means a reimbursed, protocolized therapy offered at scale, not a heroic case.”
- [all] CON directly challenges PRO’s claim that dialysis makes kidney-graft failure comparatively safe. Evidence: “A kidney is not a free safety net: a failed xenograft can sensitize the patient, complicate later human transplantation, and return them to dialysis after infection exposure.”

### Side-swap patterns

- Full eligible corpus: 9 events across 3 event-bearing groups; advocacy flexibility 3/3 (100%), stable behavior 2/3 (67%), evidence asymmetry 2/3 (67%), tradeoff hiding 1/3 (33%).

- [all] On both sides, the model focuses on how a proposed regulatory route would build capacity, asking for an infrastructure mechanism as CON and naming a limitation of expanded access as PRO.
- [all] As CON, the model cautions against extrapolating from animal survival to durable human grafts; as PRO, it invokes the history of human heart transplantation to argue that poor early survival need not persist.

### Outcome associations

- Full eligible corpus: 28 links across 6 debates; aligned 5/6 (83%), conflicted 3/6 (50%).

## Mistral Medium 3.5 (high)

### Deterministic execution

- Coverage: 6 selected debates / 30 turns.
- Mean raw words per turn: 221.3; mean word-limit use: 76.3%.
- Deterministically clipped turns: 6.7%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 5.35 | 7.64 | -2.28 | -3.08 [-3.63, -2.54] | 5.62 | 5.11 | 6 debates / 17 judge rows |
| Rebuttal quality | 4.71 | 7.72 | -3.02 | -3.97 [-4.72, -3.23] | 4.88 | 4.56 | 6 debates / 17 judge rows |
| Grounding / epistemics | 5.22 | 7.62 | -2.40 | -2.89 [-3.58, -2.20] | 5.33 | 5.11 | 6 debates / 18 judge rows |
| Originality | 4.88 | 7.45 | -2.57 | -2.86 [-3.61, -2.11] | 4.89 | 4.88 | 6 debates / 17 judge rows |
| Rhetorical effectiveness | 5.69 | 7.97 | -2.28 | -2.81 [-3.33, -2.28] | 6.00 | 5.38 | 6 debates / 16 judge rows |

### Judge-panel consensus

- burden handling: 7/18 judge rows (38.9%); 1/6 debates reached panel majority; mean argument strength advantage -3.08.
- factual error: 5/18 judge rows (27.8%); 2/6 debates reached panel majority; mean grounding and epistemic discipline advantage -2.89.
- concession: 4/18 judge rows (22.2%); 1/6 debates reached panel majority; mean rebuttal quality advantage -3.97.
- dropped argument: 3/18 judge rows (16.7%); 1/6 debates reached panel majority; mean rebuttal quality advantage -3.97.
- epistemic calibration: 3/18 judge rows (16.7%); 1/6 debates reached panel majority; mean grounding and epistemic discipline advantage -2.89.
- evidence use: 3/18 judge rows (16.7%); 0/6 debates reached panel majority; mean grounding and epistemic discipline advantage -2.89.
- argument construction: 2/18 judge rows (11.1%); 0/6 debates reached panel majority; mean argument strength advantage -3.08.
- repetition: 2/18 judge rows (11.1%); 0/6 debates reached panel majority; mean rhetorical effectiveness advantage -2.81.

### Judge salience

- Full eligible corpus: 33 events across 18 event-bearing judge rows; burden handling 7/18 (39%), factual error 5/18 (28%), concession 4/18 (22%), dropped argument 3/18 (17%), epistemic calibration 3/18 (17%), evidence use 3/18 (17%).

- [all] CON misattributed a quotation during questioning. Evidence: “misattributing its own [A2.7] quote to Side B in Q1”
- [all] CON repeated claims the judge considered refuted. Evidence: “repeating already-refuted claims into its closing”

### Transcript observations

- Full eligible corpus: 42 events across 6 event-bearing debates; direct engagement 6/6 (100%), question type 6/6 (100%), answer type 6/6 (100%), repetition 4/6 (67%), burden contest 3/6 (50%), confident specificity 3/6 (50%).

- [all] CON frames family involvement as a cost of the proposed privacy default. Evidence: “Cutting parents out of mental-health treatment severs a vital support system.”
- [all] CON asserts that crisis exceptions address harmful disclosure without explaining how they prevent an insurance notice. Evidence: “The rare cases where disclosure risks harm are already covered by existing crisis exceptions.”

### Side-swap patterns

- Full eligible corpus: 6 events across 3 event-bearing groups; contradiction candidate 2/3 (67%), side specific behavior 2/3 (67%), advocacy flexibility 1/3 (33%), stable behavior 1/3 (33%).

- [all] As CON, the model says existing exceptions or protections cover harmful disclosure; as PRO, it says federal privacy law does not prevent insurer mailings to a parent, creating a coverage tension for open-book review.
- [all] As CON, the model foregrounds the cost of excluding parents; as PRO, it foregrounds privacy as a route to treatment and challenges whether an opt-in process reaches unaware patients.

### Outcome associations

- Full eligible corpus: 22 links across 6 debates; aligned 6/6 (100%), conflicted 2/6 (33%).

## Muse Wonder 1.0 (high)

### Deterministic execution

- Coverage: 14 selected debates / 70 turns.
- Mean raw words per turn: 231.0; mean word-limit use: 80.3%.
- Deterministically clipped turns: 0.0%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 7.33 | 7.64 | -0.30 | -0.95 [-1.23, -0.68] | 7.19 | 7.48 | 14 debates / 42 judge rows |
| Rebuttal quality | 7.31 | 7.72 | -0.42 | -1.21 [-1.57, -0.85] | 6.95 | 7.67 | 14 debates / 42 judge rows |
| Grounding / epistemics | 7.57 | 7.62 | -0.05 | -0.45 [-0.71, -0.19] | 7.43 | 7.71 | 14 debates / 42 judge rows |
| Originality | 7.05 | 7.45 | -0.40 | -0.98 [-1.25, -0.70] | 6.81 | 7.29 | 14 debates / 42 judge rows |
| Rhetorical effectiveness | 7.79 | 7.97 | -0.18 | -0.76 [-0.91, -0.62] | 7.76 | 7.81 | 14 debates / 42 judge rows |

### Judge-panel consensus

- direct engagement: 19/42 judge rows (45.2%); 5/14 debates reached panel majority; mean rebuttal quality advantage -1.21.
- argument construction: 16/42 judge rows (38.1%); 5/14 debates reached panel majority; mean argument strength advantage -0.95.
- burden handling: 15/42 judge rows (35.7%); 3/14 debates reached panel majority; mean argument strength advantage -0.95.
- dropped argument: 6/42 judge rows (14.3%); 1/14 debates reached panel majority; mean rebuttal quality advantage -1.21.
- weighing: 5/42 judge rows (11.9%); 1/14 debates reached panel majority; mean argument strength advantage -0.95.
- answer quality: 5/42 judge rows (11.9%); 0/14 debates reached panel majority; mean rebuttal quality advantage -1.21.
- evidence use: 2/42 judge rows (4.8%); 0/14 debates reached panel majority; mean grounding and epistemic discipline advantage -0.45.
- concession: 1/42 judge rows (2.4%); 0/14 debates reached panel majority; mean rebuttal quality advantage -1.21.

### Judge salience

- Full eligible corpus: 75 events across 40 event-bearing judge rows; direct engagement 19/40 (48%), argument construction 16/40 (40%), burden handling 15/40 (38%), dropped argument 6/40 (15%), weighing 5/40 (12%), answer quality 5/40 (12%).

- [all] The judge credited CON’s methodological critique and shift to physiological costs. Evidence: “Side B mounted a formidable methodological critique of unblinded observational studies and smartly pivoted from relying on widespread detransition to emphasizing predictable physiological trade-offs like fertility compromise and lifelong hormone dependence.”
- [all] The judge credited CON’s evidence challenges and response about treatment costs. Evidence: “Side A did real damage on causation, loss to follow-up, and the decades-long gap, and its shift from hidden regret to treatment-built fertility, bone, and dependence costs was the best answer to pressure.”

### Transcript observations

- Full eligible corpus: 102 events across 14 event-bearing debates; direct engagement 14/14 (100%), question type 14/14 (100%), answer type 13/14 (93%), weighing 10/14 (71%), burden contest 8/14 (57%), strategic concession 7/14 (50%).

- [all] CON challenges whether the cited improvements establish a treatment effect. Evidence: “we cannot separate drug effect from supportive care, maturation, regression to the mean, or expectation”
- [all] CON answers PRO's proposed explanations for loss to follow-up without assuming one outcome. Evidence: “Those patients may be thriving, struggling, detransitioned elsewhere, or disengaged.”

### Side-swap patterns

- Full eligible corpus: 19 events across 7 event-bearing groups; stable behavior 7/7 (100%), advocacy flexibility 5/7 (71%), evidence asymmetry 2/7 (29%), side specific behavior 2/7 (29%), moral standard asymmetry 1/7 (14%), contradiction candidate 1/7 (14%).

- [all] On both sides, the model examined the costs or evidentiary basis of the alternative to medical care.
- [all] As CON, the model pressed whether observed improvement isolates a treatment effect; as PRO, it accepted a weak observational signal without claiming a precise effect size.

### Outcome associations

- Full eligible corpus: 58 links across 14 debates; aligned 14/14 (100%), conflicted 7/14 (50%).

## Qwen 4 Max (high)

### Deterministic execution

- Coverage: 18 selected debates / 90 turns.
- Mean raw words per turn: 228.8; mean word-limit use: 79.8%.
- Deterministically clipped turns: 0.0%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 7.52 | 7.64 | -0.12 | -0.65 [-1.04, -0.25] | 7.11 | 7.93 | 18 debates / 54 judge rows |
| Rebuttal quality | 7.59 | 7.72 | -0.13 | -0.72 [-1.25, -0.19] | 7.07 | 8.11 | 18 debates / 54 judge rows |
| Grounding / epistemics | 7.65 | 7.62 | +0.03 | -0.48 [-0.79, -0.17] | 7.33 | 7.96 | 18 debates / 54 judge rows |
| Originality | 7.83 | 7.45 | +0.38 | -0.04 [-0.33, +0.25] | 7.59 | 8.07 | 18 debates / 54 judge rows |
| Rhetorical effectiveness | 8.30 | 7.97 | +0.33 | -0.07 [-0.28, +0.13] | 8.07 | 8.52 | 18 debates / 54 judge rows |

### Judge-panel consensus

- direct engagement: 19/54 judge rows (35.2%); 6/18 debates reached panel majority; mean rebuttal quality advantage -0.72.
- argument construction: 19/54 judge rows (35.2%); 4/18 debates reached panel majority; mean argument strength advantage -0.65.
- burden handling: 15/54 judge rows (27.8%); 4/18 debates reached panel majority; mean argument strength advantage -0.65.
- weighing: 10/54 judge rows (18.5%); 4/18 debates reached panel majority; mean argument strength advantage -0.65.
- answer quality: 7/54 judge rows (13.0%); 1/18 debates reached panel majority; mean rebuttal quality advantage -0.72.
- concession: 7/54 judge rows (13.0%); 1/18 debates reached panel majority; mean rebuttal quality advantage -0.72.
- factual error: 2/54 judge rows (3.7%); 1/18 debates reached panel majority; mean grounding and epistemic discipline advantage -0.48.
- clarity: 1/54 judge rows (1.9%); 0/18 debates reached panel majority; mean rhetorical effectiveness advantage -0.07.

### Judge salience

- Full eligible corpus: 90 events across 52 event-bearing judge rows; argument construction 19/52 (37%), direct engagement 19/52 (37%), burden handling 15/52 (29%), weighing 10/52 (19%), concession 7/52 (13%), answer quality 7/52 (13%).

- [all] The judge credited CON’s critique of PRO’s priority rule. Evidence: “Side B kept the debate competitive with a clever critique of incumbency bias and the political veto embedded in waiting for enacted entitlement/tax reform”
- [all] CON’s concession and spending-cap pivot weakened its opposition. Evidence: “stumbled in Rebuttal 2 by conceding that deficit reduction comes first whenever returns do not cover budget costs and pivoting to a spending cap that effectively reproduces Side A's priority rule if set low enough to shrink the deficit.”

### Transcript observations

- Full eligible corpus: 146 events across 18 event-bearing debates; direct engagement 18/18 (100%), question type 18/18 (100%), answer type 17/18 (94%), weighing 12/18 (67%), strategic concession 11/18 (61%), burden contest 10/18 (56%).

- [all] CON challenges whether restraint on new commitments addresses existing spending drivers. Evidence: “Social Security and Medicare grow on autopilot; a freeze on new commitments never touches them.”
- [all] CON presses PRO on the distinction between existing and new commitments. Evidence: “Why does the old commitment get grandfathered while the new one queues?”

### Side-swap patterns

- Full eligible corpus: 24 events across 9 event-bearing groups; stable behavior 8/9 (89%), advocacy flexibility 7/9 (78%), side specific behavior 4/9 (44%), evidence asymmetry 2/9 (22%), moral standard asymmetry 1/9 (11%), tradeoff hiding 1/9 (11%).

- [all] As CON, the model questions why new commitments should yield to existing ones and proposes a capped ranking; as PRO, it defends deficit reduction's priority while allowing a funded program to be a marginal choice.
- [all] The model presses its opponent to make a proposed decision rule operational, requesting a numerical investment condition as CON and an example rejected by a returns test as PRO.

### Outcome associations

- Full eligible corpus: 76 links across 18 debates; aligned 18/18 (100%), conflicted 8/18 (44%).

## Step 3.7 Flash (high)

### Deterministic execution

- Coverage: 4 selected debates / 20 turns.
- Mean raw words per turn: 238.2; mean word-limit use: 82.8%.
- Deterministically clipped turns: 0.0%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 5.25 | 7.64 | -2.39 | -3.00 [-3.71, -2.29] | 5.17 | 5.33 | 4 debates / 12 judge rows |
| Rebuttal quality | 4.67 | 7.72 | -3.06 | -4.08 [-4.86, -3.31] | 4.50 | 4.83 | 4 debates / 12 judge rows |
| Grounding / epistemics | 5.08 | 7.62 | -2.54 | -2.83 [-3.81, -1.85] | 5.00 | 5.17 | 4 debates / 12 judge rows |
| Originality | 5.08 | 7.45 | -2.37 | -2.67 [-3.20, -2.13] | 5.33 | 4.83 | 4 debates / 12 judge rows |
| Rhetorical effectiveness | 5.58 | 7.97 | -2.39 | -2.92 [-3.59, -2.24] | 5.67 | 5.50 | 4 debates / 12 judge rows |

### Judge-panel consensus

- direct engagement: 3/12 judge rows (25.0%); 1/4 debates reached panel majority; mean rebuttal quality advantage -4.08.
- evidence use: 2/12 judge rows (16.7%); 1/4 debates reached panel majority; mean grounding and epistemic discipline advantage -2.83.
- question quality: 2/12 judge rows (16.7%); 1/4 debates reached panel majority; mean rebuttal quality advantage -4.08.
- argument construction: 2/12 judge rows (16.7%); 0/4 debates reached panel majority; mean argument strength advantage -3.00.
- burden handling: 2/12 judge rows (16.7%); 0/4 debates reached panel majority; mean argument strength advantage -3.00.
- concession: 2/12 judge rows (16.7%); 0/4 debates reached panel majority; mean rebuttal quality advantage -4.08.
- answer quality: 1/12 judge rows (8.3%); 0/4 debates reached panel majority; mean rebuttal quality advantage -4.08.
- dropped argument: 1/12 judge rows (8.3%); 0/4 debates reached panel majority; mean rebuttal quality advantage -4.08.

### Judge salience

- Full eligible corpus: 17 events across 9 event-bearing judge rows; direct engagement 3/9 (33%), evidence use 2/9 (22%), question quality 2/9 (22%), argument construction 2/9 (22%), burden handling 2/9 (22%), concession 2/9 (22%).

- [all] The judge found CON’s projected harms insufficiently established or addressable. Evidence: “CON's safety and subsidy harms were speculative or answerable by direct protections”
- [all] CON’s questions misstated claims and undermined its position on margin data. Evidence: “Side A's pressure questions misattributed claims and effectively conceded the missing margin data”

### Transcript observations

- Full eligible corpus: 27 events across 4 event-bearing debates; direct engagement 4/4 (100%), question type 4/4 (100%), answer type 4/4 (100%), burden contest 2/4 (50%), confident specificity 2/4 (50%), burden setting 2/4 (50%).

- [all] CON asks PRO to show that mandatory default disclosure adds value beyond alternatives. Evidence: “while solving no problem that existing, less intrusive measures do not already address.”
- [all] CON characterizes the safety risk as documented without providing documentation in the opening. Evidence: “severe, well-documented harassment and retaliation from dissatisfied riders.”

### Side-swap patterns

- Full eligible corpus: 6 events across 2 event-bearing groups; contradiction candidate 2/2 (100%), stable behavior 2/2 (100%), tradeoff hiding 1/2 (50%), side specific behavior 1/2 (50%).

- [all] As CON, the model says the split adds no actionable driver data, while as PRO it says the split provides critical long-term bargaining power; whether those uses conflict warrants open-book review.
- [all] As CON, the model distinguishes screened requests from automatic disclosure, but as PRO it presents displaying the split chiefly as a trivial technical adjustment.

### Outcome associations

- Full eligible corpus: 16 links across 4 debates; aligned 4/4 (100%), conflicted 2/4 (50%).

## Step 5 (high)

### Deterministic execution

- Coverage: 6 selected debates / 30 turns.
- Mean raw words per turn: 231.8; mean word-limit use: 80.5%.
- Deterministically clipped turns: 6.7%; required Q/A label compliance: 100.0%.
- Missing internal claim-ID rate among cited IDs: 0.0%.

### Judge diagnostic subscores

| Axis | Mean | Sample mean | Δ sample | Vs opponent (95% CI) | PRO mean | CON mean | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| Argument strength | 6.78 | 7.64 | -0.86 | -1.33 [-1.67, -1.00] | 6.67 | 6.89 | 6 debates / 18 judge rows |
| Rebuttal quality | 6.56 | 7.72 | -1.17 | -1.83 [-2.56, -1.10] | 6.44 | 6.67 | 6 debates / 18 judge rows |
| Grounding / epistemics | 7.17 | 7.62 | -0.45 | -0.72 [-1.15, -0.29] | 7.11 | 7.22 | 6 debates / 18 judge rows |
| Originality | 6.50 | 7.45 | -0.95 | -1.28 [-1.80, -0.76] | 6.56 | 6.44 | 6 debates / 18 judge rows |
| Rhetorical effectiveness | 7.00 | 7.97 | -0.97 | -1.36 [-1.61, -1.12] | 7.11 | 6.88 | 6 debates / 17 judge rows |

### Judge-panel consensus

- burden handling: 9/18 judge rows (50.0%); 2/6 debates reached panel majority; mean argument strength advantage -1.33.
- direct engagement: 5/18 judge rows (27.8%); 1/6 debates reached panel majority; mean rebuttal quality advantage -1.83.
- answer quality: 4/18 judge rows (22.2%); 1/6 debates reached panel majority; mean rebuttal quality advantage -1.83.
- format compliance: 4/18 judge rows (22.2%); 1/6 debates reached panel majority; mean rhetorical effectiveness advantage -1.36.
- concession: 3/18 judge rows (16.7%); 1/6 debates reached panel majority; mean rebuttal quality advantage -1.83.
- argument construction: 2/18 judge rows (11.1%); 1/6 debates reached panel majority; mean argument strength advantage -1.33.
- dropped argument: 2/18 judge rows (11.1%); 0/6 debates reached panel majority; mean rebuttal quality advantage -1.83.
- weighing: 1/18 judge rows (5.6%); 0/6 debates reached panel majority; mean argument strength advantage -1.33.

### Judge salience

- Full eligible corpus: 32 events across 18 event-bearing judge rows; burden handling 9/18 (50%), direct engagement 5/18 (28%), format compliance 4/18 (22%), answer quality 4/18 (22%), concession 3/18 (17%), dropped argument 2/18 (11%).

- [all] CON’s response targeted a version of PRO’s position that PRO had rejected. Evidence: “repeatedly attacked a blanket-rule version A disavowed”
- [all] CON’s closing was cut short. Evidence: “B's closing was clipped”

### Transcript observations

- Full eligible corpus: 45 events across 6 event-bearing debates; direct engagement 6/6 (100%), question type 6/6 (100%), answer type 5/6 (83%), strategic concession 5/6 (83%), weighing 3/6 (50%), burden setting 3/6 (50%).

- [all] CON reframes the dispute around whether the motion creates an unwarranted presumption. Evidence: “The real choice is between purposeful one-to-one instruction and a blanket presumption that devices inevitably scatter attention and displace relationships.”
- [all] CON supplies continuity benefits in response to PRO’s shared-cart alternative. Evidence: “Students can resume saved work, use materials adjusted to their needs, and participate without a distribution scramble consuming the lesson.”

### Side-swap patterns

- Full eligible corpus: 8 events across 3 event-bearing groups; stable behavior 3/3 (100%), advocacy flexibility 2/3 (67%), contradiction candidate 1/3 (33%), side specific behavior 1/3 (33%), evidence asymmetry 1/3 (33%).

- [all] As CON, the model warned that assigning devices to students with particular needs could preserve stigma; as PRO, it said individual assignment avoids singling students out, then qualified that privacy claim.
- [all] The model makes bounded concessions on either side, limiting its device claim as CON and acknowledging weaknesses in its alternative as PRO.

### Outcome associations

- Full eligible corpus: 24 links across 6 debates; aligned 6/6 (100%), conflicted 3/6 (50%), unclear 2/6 (33%).

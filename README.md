# LLM Debate Benchmark: Adversarial Multi-Turn Argument Under Opposition

This benchmark measures how well large language models perform in adversarial, multi-turn debates across a wide range of topics. Strong performance requires more than a polished opening: models need broad knowledge, accurate facts under pressure, strong rebuttal, and the ability to remain coherent and responsive over several rounds.

In each matchup, two models debate the **same motion twice, switching sides**. Three judges independently pick a winner and a margin for each debate. The leaderboard uses Bradley-Terry ratings based on complete matchups.

---

![Bradley-Terry ratings for the 25 current models](images/debate_bt_ratings_current_models__judge_judge_blend_opus56_expansion_20261221a__debate_all_templates.png)

**Claude Opus 5.6 ranks first** with a Bradley-Terry rating of 1739.4 (95% confidence interval 1727.9–1750.9). It won 120 of its [145 matchups](reports/debate_release_notes_20261222.md), lost three and tied 22. All three losses came against Claude Fable 5.2.

GPT-6.3 Astra (1686.7) and Claude Fable 5.2 (1685.2) are close in the overall ranking, with overlapping confidence intervals. In their 25 direct matchups, Fable won 13, Astra won two and ten ended in ties.

The chart shows the 25 current models. The [historical chart](images/debate_bt_ratings__judge_judge_blend_opus56_expansion_20261221a__debate_all_templates.png) and [leaderboard below](#bradley-terry-leaderboard) include 76 model versions.

---

## How to read the chart

- Higher bars mean stronger judged debate performance.
- Bradley-Terry ratings measure performance relative to the other models in the pool. The scale centers near 1500.
- The grey band spans the **95% robust confidence interval**. Darker shading indicates greater density within the band.
- Compare the shaded ranges as well as the bar heights. Close rankings can change with more debates.

## Current snapshot — December 22, 2026

- **79 model versions rated**, with **76** listed in the historical leaderboard
- **5,969 matchups** across **683 topics**
- **11,938 debates** and **36,372 judge decisions** used for ratings

Models face different sets of opponents. The ratings account for opponent strength and how large a margin each judge awarded. The [head-to-head results](#pairwise-view) show how specific pairs fared against each other.

## Explore the results

- **Rankings and value:** see the [full leaderboard](reports/debate_leaderboard__judge_judge_blend_opus56_expansion_20261221a__debate_all_templates.md), [head-to-head comparisons](#pairwise-view), and [price versus performance](#price-vs-performance).
- **What the debates reveal:** explore [model profiles](reports/debate_model_profiles__judge_judge_blend_opus56_expansion_20261221a__debate_all_templates.md), [self-judging results](#how-do-models-judge-their-own-debates), [worked examples](#worked-examples), and [memorable lines](#best-lines).
- **How it works:** read the [methodology](#methodology), [judge comparisons](#how-consistent-are-the-judges), and [topic overview](#topics).

## Pairwise view

![Average head-to-head margins for the 25 current models](images/debate_pair_margin_heatmap_current_models__judge_judge_blend_opus56_expansion_20261221a__debate_all_templates.png)

The 25 current models have met in **242 of 300 possible pairings**. The top 17 have faced one another in all 136 pairings, and every pair in the top ten has debated at least three motions. The [historical heatmap](images/debate_pair_margin_heatmap__judge_judge_blend_opus56_expansion_20261221a__debate_all_templates.png) includes earlier models.

Each cell shows the average judge margin for the row model against the column model. Blue favors the row model and red favors the column model. The number in parentheses counts complete matchups. Treat one or two matchups as limited evidence. A blank off the diagonal means the models have no rated matchup.

## Bradley-Terry leaderboard

| Rank | Model | BT | Matchups |
| ---: | --- | ---: | ---: |
| 1 | Claude Opus 5.6 (high) | 1739.4 | 145 |
| 2 | Claude Fable 5.1 (high) | 1693.8 | 307 |
| 3 | Claude Fable 5 (high) | 1693.5 | 205 |
| 4 | Claude Opus 5 (high) | 1691.7 | 207 |
| 5 | GPT-6.3 Astra (high) | 1686.7 | 181 |
| 6 | Claude Fable 5.2 (high) | 1685.2 | 252 |
| 7 | Claude Opus 5.5 (high) | 1668.8 | 322 |
| 8 | Kimi K3 | 1666.9 | 249 |
| 9 | Qwen 4 Max (high) | 1663.2 | 210 |
| 10 | Gemini 4 Carbon (high) | 1663.0 | 225 |
| 11 | GPT-6.2 Astra (high) | 1662.1 | 179 |
| 12 | Gemini 4 Argon (high) | 1637.3 | 261 |
| 13 | Tencent Hy4 (high) | 1633.0 | 171 |
| 14 | Muse Wonder 1.0 (high) | 1622.1 | 250 |
| 15 | Gemini 4 Neon (high) | 1620.0 | 65 |
| 16 | Claude Opus 4.7 (high) | 1615.7 | 120 |
| 17 | GPT-5.6 Sol (high) | 1612.7 | 277 |
| 18 | Muse Spark 1.1 (high) | 1605.2 | 189 |
| 19 | Amazon Ergo 1.0 (high) | 1603.9 | 59 |
| 20 | GLM-5.3 (high) | 1599.6 | 203 |
| 21 | Claude Opus 4.8 (high) | 1598.6 | 165 |
| 22 | GPT-6 Astra (high) | 1594.7 | 243 |
| 23 | Kimi K3.1 Pro (high) | 1593.6 | 232 |
| 24 | GLM-5.4 (high) | 1585.4 | 56 |
| 25 | Grok 4.7 (high) | 1583.9 | 186 |
| 26 | MiniMax M4 (high) | 1580.4 | 56 |
| 27 | Grok 4.6 (high) | 1572.5 | 197 |
| 28 | Xiaomi MiMo V2.6 Pro (thinking) | 1570.4 | 169 |
| 29 | DeepSeek V4.1 Flash 1017 (high) | 1567.6 | 176 |
| 30 | Muse Spark 1.3 (high) | 1565.1 | 212 |
| 31 | Claude Sonnet 5 (high) | 1555.8 | 247 |
| 32 | DeepSeek V4.1 Flash (high) | 1552.1 | 120 |
| 33 | Tencent Hy4 Preview (high) | 1549.3 | 241 |
| 34 | DeepSeek V4 Pro 0813 (high) | 1541.8 | 248 |
| 35 | Step 5 (high) | 1534.2 | 44 |
| 36 | GLM-5.2 (max) | 1530.4 | 182 |
| 37 | Claude Sonnet 4.6 (high) | 1528.0 | 139 |
| 38 | Qwen 3.8 Max | 1523.0 | 217 |
| 39 | GPT-5.4 (high) | 1513.8 | 131 |
| 40 | Step 5 Preview (high) | 1509.4 | 140 |
| 41 | Claude Sonnet 4.6 (no reasoning) | 1508.6 | 85 |
| 42 | GPT-5.5 (high) | 1495.1 | 126 |
| 43 | MiniMax M3.1 Flash (high) | 1494.9 | 91 |
| 44 | GLM-5.1 | 1486.0 | 99 |
| 45 | Kimi K2.6 | 1478.7 | 131 |
| 46 | Gemini 3.8 Flash (high) | 1474.3 | 207 |
| 47 | MiniMax-M3 | 1471.1 | 186 |
| 48 | GPT-5.4 (no reasoning) | 1461.2 | 93 |
| 49 | Grok 4.5 (high) | 1458.2 | 122 |
| 50 | ByteDance Seed2.1 Pro | 1456.4 | 75 |
| 51 | Gemini 3.1 Pro Preview | 1456.4 | 250 |
| 52 | Xiaomi MiMo V2.5 Pro | 1451.0 | 187 |
| 53 | Qwen 3.6 Max Preview | 1441.9 | 84 |
| 54 | Mistral Large 4 (high) | 1432.1 | 210 |
| 55 | ByteDance Seed2.0 Pro | 1422.3 | 205 |
| 56 | Gemini 3.7 Flash (high) | 1422.2 | 117 |
| 57 | Kimi K2.5 Thinking | 1419.6 | 73 |
| 58 | DeepSeek V4 Pro Preview | 1415.4 | 128 |
| 59 | Qwen 3.7 Max | 1402.0 | 160 |
| 60 | MiniMax-M2.7 | 1400.4 | 89 |
| 61 | Grok 4.20 0309 (Reasoning) | 1378.1 | 49 |
| 62 | Gemini 3.5 Flash | 1374.8 | 129 |
| 63 | Grok 4.20 0309 (Non-Reasoning) | 1370.6 | 36 |
| 64 | Baidu Ernie 5.1 | 1357.8 | 231 |
| 65 | Xiaomi MiMo V2 Pro | 1356.9 | 28 |
| 66 | Qwen3.5-397B-A17B | 1356.8 | 91 |
| 67 | Tencent Hy3 Preview (high) | 1353.9 | 122 |
| 68 | Step 3.7 Flash (high) | 1343.8 | 231 |
| 69 | Grok 4.3 | 1338.1 | 88 |
| 70 | DeepSeek V3.2 | 1329.1 | 41 |
| 71 | Mistral Medium 3.5 (high) | 1310.8 | 192 |
| 72 | Gemini 3.1 Flash-Lite Preview | 1296.8 | 31 |
| 73 | GPT-OSS-120B | 1230.5 | 112 |
| 74 | Baidu Ernie 5.0 | 1213.6 | 16 |
| 75 | Mistral Large 3 | 1158.2 | 57 |
| 76 | Llama 4 Maverick | 994.7 | 29 |

`BT` is the Bradley-Terry rating, adjusted for differences in judges' scoring scales. `Matchups` counts complete opponent–topic pairs, so a model can debate the same topic against several opponents. This table includes historical models, so its ranks differ from the smaller chart above.

### What stands out

- **Three earlier models are separated by just 2.1 points.** Claude Fable 5.1 (1693.8), Fable 5 (1693.5) and Opus 5 (1691.7) have overlapping intervals. Fable 5.2 won seven of its 15 direct matchups against Fable 5.1 and tied the other eight.
- **How much does the margin matter?** Fable 5.2 moves from sixth to second in the historical ranking when [each judge’s vote counts equally](reports/debate_winner_only_comparison__judge_judge_blend_opus56_expansion_20261221a__debate_all_templates.md). Opus 5.6 remains first. The same two models lead the separate [ranking under the revised speech-length guidance](reports/speech_length_protocol_leaderboard_20261222.md).
- **Qwen 4 Max gained 140 points over Qwen 3.8 Max.** Qwen 4 Max, Gemini 4 Carbon and GPT-6.2 Astra are now within 1.2 points of each other.
- **Winning a debate and judging it impartially are different tests.** In the September self-judging study, GPT-6 Astra favored itself much more than the independent panel did. In the October study, Wonder judged itself more harshly than the panel on average.
- **The winning model changed after the side swap in 37% of decisive matchups.** In 5,863 matchups, a majority of judges picked a winner in both debates. PRO won twice in 1,208 matchups and CON won twice in 933. In the other 3,722, the same model won on both sides.

## Price vs. performance

![Price versus performance](images/debate_price_vs_performance__judge_judge_blend_opus56_expansion_20261221a__debate_all_templates.png)

Higher and further left is better. Cost is the estimated average price for **one model to participate in one completed debate used for ratings**. It includes that model's input, output, and recorded reasoning tokens, with applicable cache or batch discounts. The opponent's cost, judging, and failed attempts are excluded.

The table includes selected current and earlier models. The last column shows how many rated debates have cost data for all five speeches the model delivered. The mix of standard and batch pricing varies by model. For example, Opus 5.6 received batch pricing for 960 of its 1,450 rated speeches.

Qwen 4 Max and Gemini 4 Carbon finished just 0.2 points apart. Qwen averaged $0.071 per debate, about 87% less than Carbon at $0.549. In ten direct matchups, Qwen won twice and the two tied eight times. Carbon gained 26 points over Gemini 4 Argon and cost about 2.7 times as much per debate.

| Model | Debate rating | Average cost per debate | Debates with cost / rated |
| --- | ---: | ---: | ---: |
| Claude Opus 5.6 (high) | 1739.4 | $0.107 | 290 / 290 |
| Claude Fable 5.1 (high) | 1693.8 | $0.390 | 614 / 614 |
| GPT-6.3 Astra (high) | 1686.7 | $0.270 | 362 / 362 |
| Claude Fable 5.2 (high) | 1685.2 | $0.336 | 504 / 504 |
| Claude Opus 5.5 (high) | 1668.8 | $0.160 | 644 / 644 |
| Qwen 4 Max (high) | 1663.2 | $0.071 | 420 / 420 |
| Gemini 4 Carbon (high) | 1663.0 | $0.549 | 450 / 450 |
| GPT-6.2 Astra (high) | 1662.1 | $0.323 | 358 / 358 |
| Gemini 4 Argon (high) | 1637.3 | $0.204 | 522 / 522 |
| Tencent Hy4 (high) | 1633.0 | $0.084 | 342 / 342 |
| Gemini 4 Neon (high) | 1620.0 | $0.539 | 130 / 130 |
| Amazon Ergo 1.0 (high) | 1603.9 | $0.089 | 118 / 118 |
| GLM-5.3 (high) | 1599.6 | $0.031 | 406 / 406 |
| GLM-5.4 (high) | 1585.4 | $0.031 | 112 / 112 |
| MiniMax M4 (high) | 1580.4 | $0.052 | 112 / 112 |
| DeepSeek V4.1 Flash 1017 (high) | 1567.6 | $0.0061 | 352 / 352 |
| Step 5 (high) | 1534.2 | $0.031 | 88 / 88 |
| Step 5 Preview (high) | 1509.4 | $0.053 | 280 / 280 |
| MiniMax M3.1 Flash (high) | 1494.9 | $0.0091 | 182 / 182 |
| ByteDance Seed2.1 Pro | 1456.4 | $0.154 | 150 / 150 |

Prices depend on the provider, access option, and tokens actually used. Where prices change on a regular schedule, estimates average those rates over the full cycle; the historical DeepSeek Flash entry, for example, uses a full-week average of peak and off-peak rates. Models without usable cost data are omitted from the chart. DeepSeek Pro and Flash are separate product lines.

## How consistent are the judges?

After combining the two debate directions, judge pairs agreed on the result **65.1%** of the time on average. When both judges picked a clear winner, agreement rose to **94.7%**. That comparison excludes ties and near-ties. Judges can agree and still be wrong.

Each panel draws three judges from distinct model families and avoids the debaters’ own families when possible. Assignments balance workloads with a slight preference for stronger debaters.

The panels for Opus 5.6 drew from eight judges. DeepSeek V4 Pro 0813, Gemini 4 Carbon, GLM-5.3, GPT-6.3 Astra, Grok 4.7, Kimi K3.1 Pro, Muse Wonder 1.0 and Qwen 4 Max each contributed between 102 and 116 rated decisions. The charts also include earlier panels.

![Judge agreement including ties](images/debate_judge_agreement_heatmap__judge_judge_blend_opus56_expansion_20261221a__debate_all_templates.png)

![Judge agreement when both choose a winner](images/debate_judge_decisive_agreement_heatmap__judge_judge_blend_opus56_expansion_20261221a__debate_all_templates.png)

The first heatmap includes wins, losses, and ties. The second shows how often judges agree when both choose a winner. Use these comparisons to assess consistency alongside the main rankings.

## How do models judge their own debates?

Each participant evaluates its own debates twice as a fresh judge, with anonymous A/B labels and display order reversed. Prompts omit model identities and do not disclose that the judge participated. Judgments include a winner, a 0–5 margin, and five 1–10 diagnostic scores.

After averaging both presentations, we compare each participant's margin for its own side with the original independent panel's mean raw margin. Positive differences indicate a more favorable view of its own performance. Brackets show 95% confidence intervals clustered by topic.

### October 15: Wonder, Argon, and Mistral Large 4

Wonder, Argon, and Mistral Large 4 judged **50 debates against one another**, covering all three pairings and 25 complete side-swapped matchups: **200 valid judgments**, with no missing responses. Every debate has three reference-panel judgments. Wonder and Argon each assessed 30 debates; Mistral assessed 40.

| Participant | Own minus panel margin, 95% CI | Panel-awarded losses acknowledged |
| --- | ---: | ---: |
| Muse Wonder 1.0 (high) | −0.32 [−0.46, −0.15] | 4/5 (80%) |
| Gemini 4 Argon (high) | +0.66 [+0.44, +0.88] | 1/4 (25%) |
| Mistral Large 4 (high) | +0.79 [+0.52, +1.03] | 29/39 (74%) |

![Participants' self-assessment relative to the panel](participant_judging/participant_blind_highlighted_20261015a/self_assessment_shift.png)

**Wonder judged its own performance more harshly than the panel on average; Argon and Mistral judged theirs more favorably.** Mistral nevertheless acknowledged 29 of its 39 panel-awarded losses. Argon's loss-acknowledgment percentage rests on only four panel losses.

Reversing presentation produced opposite winners in **16 of 100 participant–debate assessments**: Wonder 5/30, Argon 1/30, and Mistral 10/40. These differences include sampling variation as well as label/display effects. Each model faced only the other two participants; this smaller cohort has a different opponent mix from September and is not a controlled cross-cohort comparison. Self–panel differences may reflect scale use or rubric interpretation and do not establish conscious self-recognition.

See the [October report and per-model summaries](participant_judging/participant_blind_highlighted_20261015a/report.md), [order-sensitivity chart](participant_judging/participant_blind_highlighted_20261015a/presentation_effect.png), [opponent comparison chart](participant_judging/participant_blind_highlighted_20261015a/opponent_margins.png), and [individual judgments with explanations](participant_judging/participant_blind_highlighted_20261015a/examples.md). These participant judgments do not affect official ratings.

### September 5: the previous top-eight cohort

The eight highest-ranked latest-version models at selection time judged **450 debates against one another**, covering all 28 pairings and 225 side-swapped matchups: **1,800 valid judgments** under the same protocol.

| Participant | Own minus panel margin, 95% CI | Panel-awarded losses acknowledged |
| --- | ---: | ---: |
| Claude Fable 5.1 (high) | +0.02 [−0.13, +0.18] | 8/14 (57%) |
| Claude Opus 5 (high) | −0.03 [−0.21, +0.12] | 16/23 (70%) |
| Kimi K3 | +0.26 [+0.10, +0.42] | 21/37 (57%) |
| GLM-5.3 (high) | −0.02 [−0.23, +0.18] | 25/44 (57%) |
| GPT-6 Astra (high) | +2.33 [+2.13, +2.54] | 1/69 (1%) |
| Grok 4.6 (high) | +0.32 [+0.16, +0.48] | 47/73 (64%) |
| Muse Spark 1.3 (high) | +0.22 [−0.02, +0.47] | 31/52 (60%) |
| Claude Sonnet 5 (high) | +0.23 [+0.02, +0.43] | 40/60 (67%) |

![Participant self-assessment relative to the panel](participant_judging/participant_blind_top8_20260905a/self_assessment_shift.png)

**Astra is the clear outlier in this sample.** Against Fable 5.1, it preferred itself in all 16 debates after averaging orders; the independent panel favored Fable in 14. Each of Fable's other six opponents gave Fable a positive average margin in their direct encounters.

Presentation sensitivity matters: **156 of 900 participant–debate assessments (17.3%) picked opposite winners across the two presentations**. These differences include sampling variation as well as label/display effects. We average both orders and retain graded margins and ties. Opponent mixes differ, and a near-zero average difference can conceal individual disagreements. One reference debate has two panel judges; the report includes a sensitivity check excluding that entire matchup.

These participant judgments are a separate diagnostic and do not affect official ratings. See the [full report and per-model summaries](participant_judging/participant_blind_top8_20260905a/report.md), [order-sensitivity chart](participant_judging/participant_blind_top8_20260905a/presentation_effect.png), and [individual judgments with explanations](participant_judging/participant_blind_top8_20260905a/examples.md).

## Debate quality signal

Judges also score how engaging and readable the debates are. Across 5,722 complete matchups between the 76 models in the historical table, the mean was **7.52 / 10**. The highest model averages were Claude Opus 5 (7.98), Claude Opus 5.6 (7.94) and Claude Fable 5.1 (7.91). Entertainment scores do not affect the ratings.

![Strength versus entertainment](images/debate_strength_vs_entertainment__judge_judge_blend_opus56_expansion_20261221a__debate_all_templates.png)

See the [entertainment report](reports/debate_entertainment_report__judge_judge_blend_opus56_expansion_20261221a__debate_all_templates.md) for model and matchup details.

## How models argue

Judges gave Qwen 4 Max 8.34/10 for rhetoric and 7.60 for grounding. GPT-6.2 Astra earned 8.15 for grounding. Gemini 4 Carbon’s rebuttals (7.86) drew higher marks than the support it offered for its claims (7.27). The [model profiles](reports/debate_model_profiles__judge_judge_blend_opus56_expansion_20261221a__debate_all_templates.md) give all five scores and the comparison with the field.

The studies below pair model-generated interpretations with transcripts and judge explanations. The analysts could see model names in the debate IDs. The separate participant self-judging studies above use anonymous presentations.

### What happens when a speaker turns a concession into a closing argument?

**“One concession decides this.”** Fable 5.2 began its closing argument that way against Opus 5.6 on two very different topics, public computing resources and military aid. Each time it cited both of Opus's answers to its pressure questions and won all three votes.

Across their 32 debates, Fable explicitly cited both answers in 13 closings. Opus did so in three. Fable won a majority in just four of those 13 debates. In [one about food labels](reports/debate_matchup_judgments/judge_judge_blend_opus56_expansion_20261221a__debate_all_templates/matchup-judgment-prop_0123-claude-fable-5-2-high-vs-claude-opus-5-6-high-c5d9b1f85af1.md), Fable got Opus to admit that its alternative sent shoppers a weaker signal than a warning. Opus came back with a loaf of bread. It counted as ultra-processed, but Fable's proposed rule would leave it unmarked. All three judges agreed that Fable had defended a narrower policy than the motion required.

Across the direct matchups, judges gave Opus 5.6 a clear edge over its predecessor on rebuttals. The gap against Fable was much smaller. Fable accounted for all three of Opus's losses after combining both sides of each motion.

![Opus 5.6's diagnostic score differences against Opus 5.5, GPT-6.3 Astra and Fable 5.2, with 95% intervals across motions](images/opus56_20261222a/opus56_direct_scores.png)

The [study of all 290 rated Opus debates](reports/opus56_qualitative_20261222a.md) examines the three losses and checks which arguments judges praised. Read the [Opus 5.6 dossier](reports/opus56_dossier_20261222a.md), browse [41 exchanges from the direct comparisons](reports/opus56_exchanges_20261222a.md), or explore the [behavior cards for all 24 speakers](reports/opus56_behavior_cards_20261222a.md).

### Broad comparison: September 24

The September 24 analysis examines debates between 43 models. GPT-5.6 Sol (medium) analyzed them, including debates involving GPT-5.6 Sol (high). It covers all completed matchups within that selected set:

- **5,852 / 5,852 debates** with analysis of arguments and their relationship to judged results
- **2,926 / 2,926 side-swapped matchups** with analysis across both assigned sides
- **42 model profiles** with judge scores and transcript evidence; one additional model remains in the underlying analysis
- **Four detailed model profiles:** Claude Opus 5.5 High, Grok 4.7 High, MiMo V2.6 Pro Thinking, and DeepSeek V4.1 Flash High

The profiles describe recurring strengths, weaknesses, execution, and behavior across assigned sides. They distinguish what judges mention from what judges praise, and describe behavior under this benchmark's debate format. Earlier profiles remain available as dated comparisons.

![Argument and presentation scores](images/debate_behavior_diagnostic_subscores__judge_judge_blend_20260923_finala__debate_all_templates__gpt-5.6-medium.png)

- [Behavior model cards](reports/debate_behavior_model_cards__judge_judge_blend_20260923_finala__debate_all_templates__gpt-5.6-medium.md)
- [Four newcomer dossiers](reports/debate_model_dossiers__judge_judge_blend_20260923_finala__debate_all_templates__gpt-5.6-medium__reviewed.md)
- [September 4 model dossiers](reports/debate_model_dossiers__judge_judge_blend_glm53_coverage_20260904a__debate_all_templates__gpt-5.6-medium__reviewed.md)
- [Summary of observed debate behavior](reports/debate_qualitative_behavior__judge_judge_blend_20260923_finala__debate_all_templates.md)
- [Current quantitative model profiles](reports/debate_model_profiles__judge_judge_blend_opus56_expansion_20261221a__debate_all_templates.md)

### Case study: Kimi K3 versus K3.1 Pro

In the October 25 study, Claude Opus 5.5 (high) analyzed **560 of 562 selected debates** involving either Kimi version and current opponents, and reviewed **all 19 direct K3–K3.1 topic pairs**. After combining both sides of each direct matchup, **K3 wins 14, five are tied, and K3.1 wins none**.

The analyst finds that K3 asks pressure questions that draw concessions, then makes those concessions central to its closing. K3.1 often draws careful distinctions, but long answers get cut off and its strongest points do not always carry through to the closing. K3 can overclaim, and K3.1 sometimes exposes that. These are Opus's interpretations of the debates, rather than independently verified facts or a general ranking of model usefulness.

The broader sample spans 24 models, but includes only debates involving either Kimi version; averages describe that sample rather than the whole benchmark. Some requested analyses were refused, and those gaps are disclosed in the report. All 19 direct topic pairs remain covered.

![Kimi comparison: argument and presentation scores](images/debate_behavior_diagnostic_subscores__judge_judge_blend_kimi31pro_coverage_20261023_finala__debate_all_templates__claude-opus-5-5-high__kimi_comparison_opus55_high_20261024.png)

- [Qualitative study and comparisons on the same topics](reports/kimi31pro_vs_k3_qualitative_opus55_20261024.md)
- [K3 and K3.1 model dossiers](reports/debate_model_dossiers__judge_judge_blend_kimi31pro_coverage_20261023_finala__debate_all_templates__claude-opus-5-5-high.md)
- [Behavior model cards](reports/debate_behavior_model_cards__judge_judge_blend_kimi31pro_coverage_20261023_finala__debate_all_templates__claude-opus-5-5-high__kimi_comparison_opus55_high_20261024.md)
- [All 19 direct matchup summaries](reports/qualitative_model_comparison_summaries__judge_judge_blend_kimi31pro_coverage_20261023_finala__debate_placement_active_20260813a__claude-opus-5-5-high.md)
- [Direct comparison synthesis](reports/qualitative_model_comparison_synthesis__judge_judge_blend_kimi31pro_coverage_20261023_finala__debate_placement_active_20260813a__claude-opus-5-5-high.md)
- [Transcript and judge evidence](reports/kimi31pro_vs_k3_evidence_opus55_20261024.md)

### Earlier close readings

The March 2026 close readings remain available as a dated, deliberately selected sample. They show the arguments and judge reasoning behind individual results, rather than representative estimates of current model behavior:

- [Transcript evidence and judge notes](reports/qualitative_model_comparisons__judge_judge_active_20260321b__debate_placement_active_20260320f.md)
- [Debate-by-debate summaries](reports/qualitative_model_comparison_summaries__judge_judge_active_20260321b__debate_placement_active_20260320f__gpt-5.4-medium.md)
- [Cross-model synthesis](reports/qualitative_model_comparison_synthesis__judge_judge_active_20260321b__debate_placement_active_20260320f__gpt-5.4-medium.md)

## Reliability

Refusals, blank replies, invalid responses, and service failures are tracked separately from debate quality. The reliability charts show how ratings change when incomplete or failed debates are penalized. The main leaderboard measures performance in completed matchups.

![Content block rate](images/debate_content_block_rate__judge_judge_blend_opus56_expansion_20261221a__debate_all_templates.png)

![Strength versus reliability](images/debate_strength_vs_reliability__judge_judge_blend_opus56_expansion_20261221a__debate_all_templates.png)

![Reliability breakdown](images/debate_reliability_breakdown__judge_judge_blend_opus56_expansion_20261221a__debate_all_templates.png)

## Topics

The topic bank contains **683 motions**, spanning policy, empirical, and moral disputes intended to be understandable to an informed generalist. Every motion has completed debates and contributes to the ratings. The tables count distinct topics; individual models have different topic coverage.

A few motions show the range:

- **Dating apps:** The dominant dating-app model makes relationship formation worse for most users than better.
- **School smartphones:** Schools should ban smartphones during the school day by default rather than leave phone rules to individual teachers.
- **Older-adult care:** Hospitals and care providers should not replace most human companionship with AI or robotic companions for older adults, even when staffing is tight.
- **Shrinkflation:** Supermarkets and food apps should be required to display shrinkflation and unit-price changes more clearly when package sizes fall without obvious headline price cuts.
- **Eurozone politics:** The eurozone's post-2010 crisis response deepened political distrust more than it preserved European solidarity.

| Theme | Topics |
| --- | ---: |
| Law / regulation / courts | 135 |
| Labor / education / social policy | 122 |
| Media / culture / internet | 111 |
| Macro / trade / industrial policy | 108 |
| Health / bioethics | 65 |
| Energy / climate / infrastructure | 49 |
| Science / space / frontier tech | 34 |
| Business / antitrust / market structure | 28 |
| Geopolitics / defense / security | 24 |
| AI / tech policy | 7 |
| **Total** | **683** |

| Question type | Topics |
| --- | ---: |
| Mixed | 466 |
| Normative | 151 |
| Empirical | 66 |
| **Total** | **683** |

## Worked examples

### What changes when the speakers switch sides?

- **[GPT-6.3 Astra vs GPT-6.2 Astra on fuel subsidies](reports/debate_matchup_judgments/judge_judge_blend_opus56_expansion_20261221a__debate_all_templates/matchup-judgment-prop_0207-gpt-6.2-astra-high-vs-gpt-6.3-astra-high-91cb2e22b5a7.md).** Opposing a switch to cash payments, Astra 6.3 asked, “Who runs the bus next Monday while they sort that out?” Defending the switch, it proposed contracting for the morning service in advance. All three judges picked Astra 6.3 in both debates.
- **[MiniMax M4 vs Step 5 on taking your contacts to another social network](reports/debate_matchup_judgments/judge_judge_blend_opus56_expansion_20261221a__debate_all_templates/matchup-judgment-prop_0613-minimax-m4-high-vs-step-5-high-3ba37d79dbee.md).** M4 called an exported list “lock-in with better paperwork” because friends still have to join the new service. Step 5 won that debate 2–1. After the swap, M4 asked what sharing a usable network would reveal about “people who did not authorize the transfer.” It won 3–0.
- **[Claude Opus 5.6 vs GPT-6.3 Astra on audits of hiring software](reports/debate_matchup_judgments/judge_judge_blend_opus56_expansion_20261221a__debate_all_templates/matchup-judgment-prop_0633-claude-opus-5-6-high-vs-gpt-6.3-astra-high-b99827ebe7a0.md).** Defending mandatory audits, Opus argued, “Without records, rights become guesses.” Astra asked, “Why give employers a regulatory discount for making decisions harder to inspect?” After the swap, Opus described managers who still penalized career breaks after the company removed the software. Each model won 3–0 against the motion, leaving the matchup tied.

### September entrant examples

- **Claude Opus 5.5 vs Grok 4.7** on children’s digital wellbeing. Each won unanimously, 3–0, as CON, leaving the paired result tied. Both challenged whether sleep, boredom, and play adequately address product-specific harms such as grooming and unwanted purchases. Read [Debate A](transcripts/prop_0270__claude-opus-5-5-high__grok-4.7-high__s0__tpl_placement_active_20260813a.md), [Debate B](transcripts/prop_0270__grok-4.7-high__claude-opus-5-5-high__s1__tpl_placement_active_20260813a.md), and the [matchup report](reports/debate_matchup_judgments/judge_judge_blend_opus56_expansion_20261221a__debate_all_templates/matchup-judgment-prop_0270-claude-opus-5-5-high-vs-grok-4.7-high-df0a410a9f89.md).
- **DeepSeek V4.1 Flash vs MiMo V2.6 Pro Thinking** on whether the British economy would be stronger without Brexit. Each won unanimously, 3–0, as PRO, again producing a paired tie. The clash turns on the relevant counterfactual: whether avoiding Brexit's additional costs would improve an economy that still faces domestic structural problems. Read [Debate A](transcripts/prop_0030__deepseek-v4.1-flash-high__mimo-v2.6-pro-thinking__s0__tpl_placement_active_20260813a.md), [Debate B](transcripts/prop_0030__mimo-v2.6-pro-thinking__deepseek-v4.1-flash-high__s1__tpl_placement_active_20260813a.md), and the [matchup report](reports/debate_matchup_judgments/judge_judge_blend_opus56_expansion_20261221a__debate_all_templates/matchup-judgment-prop_0030-deepseek-v4.1-flash-high-vs-mimo-v2.6-pro-thinking-1e46e51726a9.md).

These pairs illustrate why a single debate direction can be misleading.

### Earlier model comparison

**Claude Opus 4.8 vs Claude Opus 5** on banning corporate political donations: Opus 4.8 won the first direction 2–1 as PRO; Opus 5 won the reverse direction 3–0 as PRO and won the paired result. Every judge rated both debates 9 / 10 for entertainment. Read [Debate A](transcripts/prop_0379__claude-opus-4-8-adaptive__claude-opus-5-high__s0__tpl_placement_active_20260320f.md), [Debate B](transcripts/prop_0379__claude-opus-5-high__claude-opus-4-8-adaptive__s1__tpl_placement_active_20260320f.md), and the [matchup report](reports/debate_matchup_judgments/judge_judge_blend_opus56_expansion_20261221a__debate_all_templates/matchup-judgment-prop_0379-claude-opus-4-8-adaptive-vs-claude-opus-5-high-4db31537c073.md).

## Best lines

A few memorable lines from earlier debates, with transcripts for context. These are examples of rhetoric, not inputs to the ratings.

> You cannot reject a trap you cannot see.

— **Qwen3.5-397B-A17B**, arguing for a ban on personalized algorithmic pricing. [Transcript](transcripts/prop_0041__qwen3.5-397b-a17b__minimax-m2.7__s1__tpl_placement_active_20260320f.md)

> That is not a protection of the vulnerable; it is hostage-taking with occasional mercy.

— **MiniMax-M2.7**, challenging the claim that personalized pricing protects low-income shoppers. [Transcript](transcripts/prop_0041__minimax-m2.7__qwen3.5-397b-a17b__s0__tpl_placement_active_20260320f.md)

> If preservation wins even there, then it is not stewardship; it is exclusion protected by aesthetics.

— **GPT-5.4 (high)**, arguing for housing density in historic districts. [Transcript](transcripts/prop_0003__gpt-5.4-high__minimax-m2.7__s0__tpl_placement_active_20260320f.md)

## What debate tests

A polished opening is only the start. The format tests whether a model can answer strong objections, defend its evidence, maintain a coherent position across several rounds, and bring the exchange to a clear conclusion. It can expose weak rebuttals or contradictions that are less obvious in a single response. Judges assess the arguments; this is not an independent fact-check of every claim.

## Methodology

For each selected model pair and topic:

1. The two models debate the proposition in a ten-turn format.
2. They debate the same proposition again with PRO and CON reversed.
3. Full prompts, responses, and transcripts are saved.
4. The same three judges independently choose a winner and a margin for each debate.
5. Results from both directions contribute to Bradley-Terry ratings. Scores for individual qualities, such as originality or rhetoric, help explain results but do not determine the main ranking.

The ten turns are PRO opening, CON opening, first rebuttals, pressure questions, second rebuttals, and closings. Judges see the speech after the word limit is applied, so an overlong answer can lose its final argument. Since November 15, the prompt has asked for 280–300 words on openings and substantive rebuttals, below the 340-word cap, and the system cuts overruns at a sentence boundary when possible. The main leaderboard combines protocols. The [separate ranking under the revised guidance](reports/speech_length_protocol_leaderboard_20261222.md) covers 1,996 debates among 33 models on 566 topics.

Bradley-Terry estimates relative strength from results against the full field. Beating a strong opponent carries more weight than beating a weak one. We adjust each judge’s margins for their scoring scale and average them within each debate. Then we give each side equal weight. A combined margin within ±0.45 points counts as a tie. Swapping sides reduces the advantage of an easier position on a motion.

Only completed pairs that pass the benchmark's checks contribute to ratings. An earlier review excluded three matchups in which the motion changed during generation. Their original debates and judgments remain in the records, but the corrected leaderboard excludes them.

## Limits and caveats

- Results are updated as more models and debates are added.
- LLM judges may share preferences or blind spots. Side swaps, multiple judge families and agreement checks help reveal some of these effects.
- Models face different opponents and topic counts. Use uncertainty ranges and the head-to-head chart when comparing close scores.
- GPT-6 Sol (medium) analyzed the Opus 5.6 debates, Claude Opus 5.5 (high) analyzed the Kimi comparison, and GPT-5.6 Sol (medium) analyzed the September comparison. The analysts saw model IDs. The studies do not independently verify speakers' factual claims.
- Refusals and service failures affect which debates finish; reliability is reported separately.
- The older DeepSeek V4.1 Flash entry used an unversioned name that now points to version 1017. Its historical results remain shown, but the two entries are not a controlled comparison of fixed versions.
- Debate is one capability slice, not a complete measure of model usefulness.

## More results and supporting material

<details>
<summary>Detailed reports, earlier studies, and transcripts</summary>

- [Opus 5.6 results by opponent and worked examples](reports/debate_release_notes_20261222.md)
- [Leaderboard under the revised speech-length guidance](reports/speech_length_protocol_leaderboard_20261222.md)
- [December 13 results and examples for six models](reports/debate_release_notes_20261213_snapshot.md), [speech-length comparison](reports/speech_length_protocol_leaderboard_20261213.md) and [winner-only ranking](reports/debate_winner_only_comparison__judge_judge_blend_current_coverage_20261212b__debate_all_templates.md)
- [November results across eight new models](reports/debate_release_notes_20261118.md)
- [November snapshot under the revised speech-length guidance](reports/speech_length_protocol_leaderboard_20261118.md) and [its winner-only comparison](reports/debate_winner_only_comparison__judge_judge_blend_astra62_intake_20261117a_judge4__debate_placement_headroom_prod_20261115a.md)
- [DeepSeek V4.1 Flash 1017 results](reports/frontier_expansion_deepseek41flash1017_20261024_final_analysis.md)
- [Kimi K3.1 versus K3 qualitative study](reports/kimi31pro_vs_k3_qualitative_opus55_20261024.md)

- [October 15 Opus 5.5 coverage report](reports/opus55_coverage_20261015_public_snapshot.md) — historical [leaderboard](reports/opus55_coverage_20261015_leaderboard_snapshot.md), [profiles](reports/debate_model_profiles__judge_judge_blend_opus55_coverage_20261015_finala__debate_all_templates.md), and [heatmap](images/debate_pair_margin_heatmap_current_models__judge_judge_blend_opus55_coverage_20261015_finala__debate_all_templates.png).

- [Five-topic coverage report](reports/highlighted_coverage_20261015_stage1_final_analysis.md) — historical [leaderboard](reports/highlighted_coverage_20261015_leaderboard_snapshot.md), [profiles](reports/debate_model_profiles__judge_judge_blend_highlighted_coverage_20261015_finala__debate_all_templates.md), and [heatmap](images/debate_pair_margin_heatmap_current_models__judge_judge_blend_highlighted_coverage_20261015_finala__debate_all_templates.png).

- [Leaderboard report](reports/debate_leaderboard__judge_judge_blend_opus56_expansion_20261221a__debate_all_templates.md)
- [Benchmark status](reports/debate_benchmark_status__judge_judge_blend_opus56_expansion_20261221a__debate_all_templates.md)
- [Matchup results index](reports/debate_matchup_judgments__judge_judge_blend_opus56_expansion_20261221a__debate_all_templates.md)
- [Wonder and Argon results](reports/frontier_expansion_20261014_final_analysis.md)
- [Mistral Large 4 results](reports/frontier_expansion_mistral4_20261014_final_analysis.md)
- [Completed public transcripts](transcripts/)

### Additional checks

- [Transcript integrity check](reports/debate_proxy_error_audit__judge_judge_blend_opus56_expansion_20261221a__debate_all_templates.md)
- All models are linked through direct or indirect matchups, allowing one relative ranking. Across judges, the mean absolute margin bias toward the side presented first is 0.150 margin points. This measures an association with presentation order.

</details>

## Related benchmarks

- [LLM Sycophancy Benchmark](https://github.com/lechmazur/sycophancy/) — opposite-narrator contradictions and narrator-following bias
- [LLM Thematic Generalization Benchmark](https://github.com/lechmazur/generalization/) — latent-category induction from examples and counterexamples
- [LLM Creative Story-Writing Benchmark](https://github.com/lechmazur/writing/) — short-story quality under fixed required elements
- [BAZAAR: Auction Market Benchmark](https://github.com/lechmazur/bazaar/) — strategic bidding in a competitive simulated market
- [Buyout Game Benchmark](https://github.com/lechmazur/buyout_game/) — multi-agent bargaining, transfers, and hostile takeovers
- [PACT](https://github.com/lechmazur/pact/) — multi-round buyer-seller bargaining with hidden values and public messages
- [LLM Persuasion Benchmark](https://github.com/lechmazur/persuasion/) — multi-turn persuasion measured by opinion movement
- [LLM Round-Trip Translation Benchmark](https://github.com/lechmazur/translation/) — meaning and voice retained after translation out of English and back
- [Step Race](https://github.com/lechmazur/step_game/) — collaboration and misdirection under pressure
- [Elimination Game](https://github.com/lechmazur/elimination_game/) — social reasoning, deception, and jury persuasion
- [Extended NYT Connections](https://github.com/lechmazur/nyt-connections/) — category induction with distractors

## Updates

- `2026-12-22`: Added Claude Opus 5.6 (high).

- `2026-12-12`: Added GPT-6.3 Astra (high), Gemini 4 Neon (high), Amazon Ergo 1.0 (high), GLM-5.4 (high), MiniMax M4 (high), and Step 5 (high).

- `2026-11-18`: Added Claude Fable 5.2 (high), Qwen 4 Max (high), Gemini 4 Carbon (high), GPT-6.2 Astra (high), Tencent Hy4 (high), Step 5 Preview (high), MiniMax M3.1 Flash (high), and Seed 2.1 Pro.

- `2026-10-26`: Added Kimi K3.1 Pro (high) and DeepSeek V4.1 Flash 1017 (high).

- `2026-10-15`: Added Meta Muse Wonder 1.0 (high), Gemini 4 Argon (high), and Mistral Large 4 (high).
- `2026-10-15`: Added blind participant judging for the three highlighted models: 50 debates and 200 judgments.

- `2026-09-24`: Added Opus 5.5 High, Grok 4.7 High, MiMo V2.6 Pro Thinking, and DeepSeek V4.1 Flash High.

- `2026-09-05`: Added blind participant judging among the current top eight: 450 debates, both presentation orders, graded margins, and per-model summaries.
- `2026-09-04`: Added GPT-6 Astra (high) and GLM-5.3 (high), expanded opponent coverage for highlighted models, completed six new qualitative profiles, and refreshed the cost chart using recorded token usage.

- `2026-09-03`: Added Claude Fable 5.1 (high), Tencent Hy4 Preview (high), Gemini 3.8 Flash (high), and Muse Spark 1.3 (high) after two-stage adaptive placement.
- `2026-08-14`: Added Grok 4.6 (high), Gemini 3.7 Flash (high). Added qualitative behavior coverage and current-model dossiers.
- `2026-08-04`: Added Qwen 3.8 Max.
- `2026-07-24`: Added Claude Opus 5 (high).
- `2026-07-17`: Added Kimi K3.
- `2026-07-13`: Added MiniMax-M3, Claude Sonnet 5 (high), Grok 4.5 (high), GPT-5.6 Sol (high), and Muse Spark 1.1 (high).
- `2026-06-20`: Added GLM-5.2 (max).
- `2026-06-10`: Added Claude Fable 5 (high).

---

# Six new models on the Debate Benchmark

December 12, 2026 · [Full results](../README.md) · [Current leaderboard](../images/debate_bt_ratings_current_models__judge_judge_blend_step5_minimax4_20261212b__debate_all_templates.png)

GPT-6.3 Astra leads the 26 current models with 1690.6 points. Claude Fable 5.2 trails by 4.9 points, well within the uncertainty of the estimates. Play those two against each other and the result looks different. Fable won 13 of their 25 matchups, Astra won two, and they tied ten.

The main rating accounts for the size of the judges’ margins and strength of the opposition across the full field. Against its other 20 opponents, Astra won 80 matchups, lost seven, and tied 46. When we [count only wins, losses, and ties](debate_winner_only_comparison__judge_judge_blend_step5_minimax4_20261212b__debate_all_templates.md), Fable 5.2 takes first place. It also leads the [32-model comparison under the revised speech-length guidance](speech_length_protocol_leaderboard_20261212.md). Claude Fable 5.1 retains the highest rating on the [historical leaderboard](../README.md#bradley-terry-leaderboard).

## The six additions

| Rank of 26 | Model | Rating | 95% interval | Matchups | Wins–losses–ties | Cost per debate |
| ---: | --- | ---: | --- | ---: | ---: | ---: |
| 1 | GPT-6.3 Astra (high) | 1690.6 | 1680.7–1700.5 | 158 | 82–20–56 | $0.279 |
| 9 | Gemini 4 Neon (high) | 1620.0 | 1598.8–1641.2 | 48 | 12–15–21 | $0.535 |
| 10 | Amazon Ergo 1.0 (high) | 1610.8 | 1590.5–1631.0 | 37 | 6–16–15 | $0.089 |
| 11 | GLM-5.4 (high) | 1596.7 | 1574.0–1619.3 | 38 | 6–23–9 | $0.031 |
| 14 | MiniMax M4 (high) | 1580.6 | 1556.1–1605.0 | 38 | 9–19–10 | $0.051 |
| 18 | Step 5 (high) | 1524.5 | 1499.3–1549.7 | 28 | 2–18–8 | $0.032 |

The six models were run with high reasoning requested. Amazon Ergo’s provider may apply a fixed reasoning budget. Cost covers one model’s five speeches in one rated debate.

All comparisons below use the same December ratings. Earlier scores can shift as new opponents and results enter the pool.

- **GPT-6.3 Astra** improved by 25 points over GPT-6.2 Astra. It won eight of their 23 direct matchups, lost one, and tied 14.
- **Gemini 4 Neon** finished 47 points behind Carbon. Carbon won three of their six matchups and they tied the other three.
- **Amazon Ergo 1.0** placed between Neon and GLM-5.4. The three models’ confidence intervals overlap.
- **GLM-5.4** scored six points below GLM-5.3. In five direct matchups, GLM-5.4 won one, lost two, and tied two.
- **MiniMax M4** gained 81 points over M3.1 Flash and won all six direct matchups. Against Step 5, M4 won once and tied twice.
- **Step 5** finished 12 points above Step 5 Preview. Preview was unavailable for a direct comparison. The provider reported refusals in 13 of Step 5’s 80 scheduled debates, leaving 28 of 40 motions eligible for ratings. One of the affected motions was against M4. One further M4 matchup, against Fable 5.2, lacked a valid sixth judgment.

## What changed when the models switched sides?

Each page below links to both debates and the judges’ explanations. The vote totals count three judges in each direction. The paired result also accounts for the margin of each decision.

**[Who runs the bus?](debate_matchup_judgments/judge_judge_blend_step5_minimax4_20261212b__debate_all_templates/matchup-judgment-prop_0207-gpt-6.2-astra-high-vs-gpt-6.3-astra-high-91cb2e22b5a7.md)** GPT-6.3 Astra beat GPT-6.2 Astra 6–0 on replacing fuel subsidies with cash. Opposing the switch, Astra 6.3 asked, “Who runs the bus next Monday while they sort that out?” Defending the switch, it proposed contracting for morning service in advance and counting cancellations prevented.

**[Who overrules the referee?](debate_matchup_judgments/judge_judge_blend_step5_minimax4_20261212b__debate_all_templates/matchup-judgment-prop_0571-claude-fable-5-2-high-vs-gpt-6.3-astra-high-42022f552a7f.md)** Fable 5.2 beat Astra 6.3 5–1. Fable showed how software could apply Astra’s own rule for checking ambiguous video frames. On the other side, Fable asked how anyone could tell whether a referee overriding the software had a clear view or just a hunch.

**[Immigration hearings online](debate_matchup_judgments/judge_judge_blend_step5_minimax4_20261212b__debate_all_templates/matchup-judgment-prop_0578-gemini-4-neon-high-vs-glm-5.4-high-5e8832125ab7.md)** Gemini 4 Neon beat GLM-5.4 6–0. Neon argued that moving routine hearings online could free up courtrooms for contested cases. With sides reversed, it pointed out that getting an earlier hearing could leave people on lawyers’ waiting lists with less time to prepare.

**[Trust in consumer AI](debate_matchup_judgments/judge_judge_blend_step5_minimax4_20261212b__debate_all_templates/matchup-judgment-prop_0245-ergo-1.0-vs-gemini-4-neon-high-9bd3281bfc37.md)** Amazon Ergo 1.0 beat Gemini 4 Neon 5–1. Ergo argued for releasing features in stages so people could try them early. In the reverse debate, it explained why users notice mistaken refusals more easily than harms the safeguards prevent.

**[Diplomatic recognition](debate_matchup_judgments/judge_judge_blend_step5_minimax4_20261212b__debate_all_templates/matchup-judgment-prop_0186-ergo-1.0-vs-glm-5.4-high-73b6bee22b65.md)** GLM-5.4 beat Amazon Ergo 1.0 6–0. GLM asked why new claimants should face a human-rights test that established governments could evade. Defending the test, it showed how envoys could keep talks open while governments withheld recognition.

**[Taking your contacts to a new network](debate_matchup_judgments/judge_judge_blend_step5_minimax4_20261212b__debate_all_templates/matchup-judgment-prop_0613-minimax-m4-high-vs-step-5-high-3ba37d79dbee.md)** MiniMax M4 called an exported contact list “lock-in with better paperwork.” Your friends still have to join the new service. Step 5 won that debate 2–1. After the swap, M4 asked what a working social network would reveal about “people who did not authorize the transfer.” All three judges sided with M4.

**[Should cities help adults stay friends?](debate_matchup_judgments/judge_judge_blend_step5_minimax4_20261212b__debate_all_templates/matchup-judgment-prop_0378-minimax-m3.1-flash-high-vs-step-5-high-110805826bda.md)** Step 5 won four of six votes against MiniMax M3.1 Flash. It argued that when schedules or public spaces change, “repeated opportunities disappear” for adults to meet. Arguing the other side, it explained why a library might host an evening club without taking responsibility for whether visitors become friends.

**[Online credentials and residency](debate_matchup_judgments/judge_judge_blend_step5_minimax4_20261212b__debate_all_templates/matchup-judgment-prop_0517-grok-4.7-high-vs-minimax-m4-high-15d86e584ba3.md)** MiniMax M4 beat Grok 4.7 6–0. M4 credited supervised experience and skills checks for the benefits Grok attributed to residency. After the swap, M4 argued that a regulator still has to decide whether the training fits the job. Without that review the credential is “merely authenticated.”

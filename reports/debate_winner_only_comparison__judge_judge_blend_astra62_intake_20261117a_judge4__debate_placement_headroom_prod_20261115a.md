# Winner-only sensitivity

Normalized margin-based Bradley–Terry remains primary. This companion measures consistency of winning, without victory magnitude. It uses the same eligible groups and models.

Each valid preserved raw signed margin contributes loss/tie/win by its sign; exact zero is a tie. Votes are averaged within each debate direction, then equally across the two side-swapped directions. There is no additional group near-tie band. Rating point scales are not interchangeable between the two methods.

Ranks below refer to all stored models. Suppressed rows are hidden by default; overlapping intervals indicate uncertain ordering, not model equivalence.

| Model | Margin rank | Margin BT (95% CI) | Winner-only rank | Winner-only BT (95% CI) | Groups |
|---|---:|---|---:|---|---:|
| Claude Fable 5.2 (high) | 1 | 1661.3 [1646.5, 1676.1] | 1 | 2786.3 [2672.3, 2900.3] | 51 |
| Claude Opus 5.5 (high) | 2 | 1636.1 [1618.7, 1653.4] | 2 | 2585.5 [2470.3, 2700.8] | 53 |
| Claude Fable 5.1 (high) | 3 | 1626.7 [1608.1, 1645.2] | 3 | 2579.4 [2430.5, 2728.3] | 56 |
| Qwen 4 Max (high) | 4 | 1624.2 [1614.9, 1633.6] | 7 | 2474.0 [2394.5, 2553.6] | 169 |
| GPT-6.2 Astra (high) | 5 | 1619.2 [1610.4, 1628.0] | 4 | 2573.5 [2492.7, 2654.3] | 156 |
| Gemini 4 Carbon (high) | 6 | 1608.9 [1591.7, 1626.1] | 5 | 2492.8 [2375.5, 2610.2] | 46 |
| GPT-6 Astra (high) | 7 | 1605.3 [1588.7, 1621.9] | 6 | 2477.4 [2353.0, 2601.8] | 32 |
| Muse Wonder 1.0 (high) | 8 | 1604.7 [1582.3, 1627.2] | 8 | 2443.1 [2301.3, 2585.0] | 16 |
| Kimi K3.1 Pro (high) | 9 | 1583.3 [1563.1, 1603.5] | 9 | 2223.1 [2062.8, 2383.5] | 21 |
| Gemini 4 Argon (high) | 10 | 1569.2 [1549.2, 1589.3] | 10 | 2184.2 [2050.9, 2317.4] | 51 |
| Tencent Hy4 (high) | 11 | 1557.7 [1524.2, 1591.1] | 12 | 2036.4 [1796.3, 2276.5] | 10 |
| Grok 4.7 (high) | 12 | 1550.0 [1515.7, 1584.3] | 11 | 2069.3 [1857.4, 2281.2] | 15 |
| GLM-5.3 (high) | 13 | 1541.5 [1516.0, 1567.0] | 13 | 2002.9 [1823.7, 2182.1] | 22 |
| Xiaomi MiMo V2.6 Pro (thinking) | 14 | 1535.0 [1508.7, 1561.3] | 15 | 1939.5 [1779.0, 2099.9] | 20 |
| DeepSeek V4.1 Flash 1017 (high) | 15 | 1517.5 [1494.3, 1540.7] | 16 | 1939.3 [1764.2, 2114.5] | 25 |
| Qwen 3.8 Max | 16 | 1510.5 [1439.2, 1581.8] | 14 | 1940.0 [1507.7, 2372.4] | 4 |
| DeepSeek V4 Pro 0813 (high) | 17 | 1494.7 [1454.2, 1535.3] | 17 | 1737.6 [1448.1, 2027.1] | 14 |
| MiniMax M3.1 Flash (high) | 18 | 1460.1 [1440.5, 1479.7] | 18 | 1603.7 [1491.2, 1716.2] | 55 |
| Mistral Large 4 (high) | 19 | 1413.3 [1386.1, 1440.5] | 20 | 1317.5 [1027.8, 1607.1] | 14 |
| Gemini 3.8 Flash (high) | 20 | 1410.0 [1379.8, 1440.1] | 19 | 1352.5 [1064.8, 1640.2] | 15 |
| ByteDance Seed2.1 Pro | 21 | 1409.3 [1389.3, 1429.2] | 22 | 1150.0 [951.7, 1348.3] | 56 |
| Step 5 Preview (high) | 22 | 1408.9 [1381.7, 1436.2] | 21 | 1275.5 [885.1, 1665.9] | 12 |
| Baidu Ernie 5.1 | 23 | 1343.4 [1317.0, 1369.7] | 23 | 904.3 [650.8, 1157.8] | 14 |
| Mistral Medium 3.5 (high) | 24 | 1279.0 [1241.4, 1316.7] | 25 | 306.6 [-340.3, 953.5] | 15 |
| Step 3.7 Flash (high) | 25 | 1262.4 [1222.0, 1302.8] | 24 | 713.3 [285.6, 1141.1] | 17 |
| GPT-OSS-120B | 26 | 1167.7 [1132.1, 1203.3] | 26 | -8107.8 [-8112.1, -8103.5] | 27 |

Evaluation scope: `judge_judge_blend_astra62_intake_20261117a_judge4__debate_placement_headroom_prod_20261115a`. Companion policy: `ballot_sign_side_balanced_bt_v1`.

# Debate Benchmark Status

This status page separates the complete stored rating graph from the public view, which hides retired or superseded identities while preserving their results in the source tables.

| Measure | Full stored graph | Public view |
| --- | ---: | ---: |
| Rated model identities | 79 | 76 |
| Side-swapped matchups represented | 6,048 | 5,791 |
| Complete matchups used for ratings | 5,969 | 5,722 |

The corpus tracks **12,754 debate artifacts** on **683 retained topics**: 12,458 completed and 296 incomplete. It contains 36,631 parsed judge decisions; 83 carry parse warnings.

Reliability records include 238 terminal model-service errors and 119 content blocks. Mean public-view availability is 96.3/100.

The published rating order follows Bradley-Terry; Glicko-2 and RD are secondary scheduling diagnostics.

## Coverage checks
- Current-roster participants missing completed debates: (none)
- Current-roster participants missing ratings: (none)
- Current judges with no decisions: (none)

## Judge Diagnostics
- mean cross-judge winner agreement: 0.651
- mean absolute presented-side margin bias by judge: 0.150

## Participant coverage
| Model | Benchmark role | Debates | Errors | Content blocks | Incomplete | Rated matchups | Opponents | Topics | Avail | BT | Glicko | RD |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Claude Opus 5.6 (high) | Current roster | 299 | 1 | 1 | 0 | 145 | 23 | 150 | 99.3 | 1739.4 | 1584.2 | 42.8 |
| Claude Fable 5.1 (high) | Current roster | 639 | 21 | 13 | 0 | 307 | 40 | 287 | 95.8 | 1693.8 | 1567.7 | 29.5 |
| Claude Fable 5 (high) | Current roster | 420 | 20 | 18 | 0 | 205 | 35 | 201 | 93.2 | 1693.5 | 1617.5 | 36.1 |
| Claude Opus 5 (high) | Current roster | 416 | 4 | 1 | 0 | 207 | 33 | 187 | 98.6 | 1691.7 | 1579.3 | 35.9 |
| GPT-6.3 Astra (high) | Current roster | 389 | 13 | 3 | 0 | 181 | 25 | 201 | 93.5 | 1686.7 | 1538.2 | 38.4 |
| Claude Fable 5.2 (high) | Current roster | 552 | 16 | 8 | 2 | 252 | 33 | 266 | 95.4 | 1685.2 | 1555.6 | 32.6 |
| Claude Opus 5.5 (high) | Current roster | 668 | 14 | 10 | 4 | 322 | 44 | 313 | 95.9 | 1668.8 | 1552.2 | 28.8 |
| Kimi K3 | Current roster | 502 | 4 | 4 | 0 | 249 | 39 | 214 | 98.8 | 1666.9 | 1578.5 | 32.8 |
| Qwen 4 Max (high) | Current roster | 445 | 15 | 7 | 2 | 210 | 32 | 231 | 93.5 | 1663.2 | 1548.4 | 35.6 |
| Gemini 4 Carbon (high) | Current roster | 475 | 11 | 5 | 10 | 225 | 33 | 242 | 94.0 | 1663.0 | 1549.1 | 34.5 |
| GPT-6.2 Astra (high) | Current roster | 386 | 20 | 2 | 0 | 179 | 25 | 203 | 94.6 | 1662.1 | 1551.5 | 38.6 |
| Gemini 4 Argon (high) | Current roster | 527 | 5 | 2 | 0 | 261 | 35 | 248 | 98.9 | 1637.3 | 1550.9 | 32.0 |
| Tencent Hy4 (high) | Current roster | 349 | 7 | 1 | 0 | 171 | 33 | 164 | 97.2 | 1633.0 | 1541.5 | 39.5 |
| Muse Wonder 1.0 (high) | Current roster | 506 | 4 | 3 | 0 | 250 | 42 | 231 | 98.8 | 1622.1 | 1538.5 | 32.7 |
| Gemini 4 Neon (high) | Current roster | 130 | 0 | 0 | 0 | 65 | 17 | 65 | 100.0 | 1620.0 | 1489.0 | 63.3 |
| Claude Opus 4.7 (high) | Current roster | 246 | 4 | 3 | 0 | 120 | 32 | 122 | 97.6 | 1615.7 | 1596.6 | 47.0 |
| GPT-5.6 Sol (high) | Current roster | 557 | 5 | 3 | 0 | 277 | 41 | 242 | 98.6 | 1612.7 | 1543.8 | 31.1 |
| Muse Spark 1.1 (high) | Current roster | 379 | 5 | 5 | 0 | 189 | 30 | 177 | 98.4 | 1605.2 | 1554.1 | 37.6 |
| Amazon Ergo 1.0 (high) | Current roster | 123 | 3 | 1 | 0 | 59 | 17 | 63 | 95.2 | 1603.9 | 1476.9 | 66.4 |
| GLM-5.3 (high) | Current roster | 411 | 5 | 3 | 0 | 203 | 39 | 199 | 98.1 | 1599.6 | 1513.7 | 36.3 |
| Claude Opus 4.8 (high) | Current roster | 331 | 11 | 1 | 0 | 165 | 31 | 144 | 96.5 | 1598.6 | 1575.2 | 40.2 |
| GPT-6 Astra (high) | Current roster | 492 | 2 | 1 | 4 | 243 | 36 | 229 | 98.4 | 1594.7 | 1511.0 | 33.2 |
| Kimi K3.1 Pro (high) | Current roster | 476 | 6 | 6 | 8 | 232 | 39 | 242 | 96.3 | 1593.6 | 1509.6 | 33.9 |
| GLM-5.4 (high) | Current roster | 114 | 2 | 0 | 0 | 56 | 18 | 58 | 96.6 | 1585.4 | 1469.3 | 68.1 |
| Grok 4.7 (high) | Current roster | 375 | 3 | 2 | 0 | 186 | 35 | 178 | 98.4 | 1583.9 | 1490.2 | 37.9 |
| MiniMax M4 (high) | Current roster | 115 | 1 | 1 | 0 | 56 | 18 | 58 | 98.3 | 1580.4 | 1473.9 | 68.1 |
| Grok 4.6 (high) | Current roster | 395 | 3 | 2 | 0 | 197 | 27 | 179 | 99.0 | 1572.5 | 1493.2 | 36.8 |
| Xiaomi MiMo V2.6 Pro (thinking) | Current roster | 360 | 19 | 6 | 5 | 169 | 37 | 173 | 89.6 | 1570.4 | 1489.8 | 39.7 |
| DeepSeek V4.1 Flash 1017 (high) | Current roster | 356 | 11 | 5 | 3 | 176 | 38 | 183 | 95.1 | 1567.6 | 1507.4 | 38.9 |
| Muse Spark 1.3 (high) | Current roster | 425 | 1 | 0 | 0 | 212 | 28 | 201 | 99.5 | 1565.1 | 1499.0 | 35.5 |
| Claude Sonnet 5 (high) | Current roster | 500 | 10 | 3 | 0 | 247 | 43 | 219 | 96.9 | 1555.8 | 1517.1 | 32.9 |
| DeepSeek V4.1 Flash (high) | Current roster | 240 | 0 | 0 | 0 | 120 | 19 | 116 | 100.0 | 1552.1 | 1488.1 | 47.0 |
| Tencent Hy4 Preview (high) | Current roster | 484 | 4 | 2 | 0 | 241 | 36 | 210 | 98.8 | 1549.3 | 1497.9 | 33.3 |
| DeepSeek V4 Pro 0813 (high) | Current roster | 500 | 2 | 2 | 0 | 248 | 47 | 222 | 99.2 | 1541.8 | 1474.5 | 32.8 |
| Step 5 (high) | Current roster | 104 | 18 | 18 | 0 | 44 | 18 | 61 | 73.8 | 1534.2 | 1445.2 | 76.4 |
| GLM-5.2 (max) | Current roster | 367 | 2 | 2 | 1 | 182 | 33 | 163 | 98.4 | 1530.4 | 1520.1 | 38.3 |
| Qwen 3.8 Max | Current roster | 436 | 6 | 6 | 0 | 217 | 37 | 206 | 98.2 | 1523.0 | 1465.7 | 35.1 |
| GPT-5.4 (high) | Current roster | 275 | 5 | 0 | 0 | 131 | 30 | 139 | 97.1 | 1513.8 | 1544.0 | 45.0 |
| Step 5 Preview (high) | Current roster | 287 | 7 | 7 | 0 | 140 | 26 | 142 | 96.6 | 1509.4 | 1470.0 | 43.5 |
| GPT-5.5 (high) | Current roster | 252 | 0 | 0 | 0 | 126 | 27 | 114 | 100.0 | 1495.1 | 1511.4 | 45.9 |
| MiniMax M3.1 Flash (high) | Current roster | 188 | 4 | 4 | 0 | 91 | 28 | 96 | 96.9 | 1494.9 | 1440.8 | 53.8 |
| GLM-5.1 | Current roster | 201 | 3 | 0 | 0 | 99 | 22 | 100 | 97.1 | 1486.0 | 1514.0 | 51.6 |
| Kimi K2.6 | Current roster | 265 | 3 | 2 | 0 | 131 | 29 | 125 | 97.8 | 1478.7 | 1497.3 | 45.0 |
| Gemini 3.8 Flash (high) | Current roster | 419 | 1 | 1 | 0 | 207 | 41 | 195 | 99.5 | 1474.3 | 1447.5 | 35.9 |
| MiniMax-M3 | Current roster | 376 | 4 | 4 | 0 | 186 | 38 | 167 | 97.9 | 1471.1 | 1472.4 | 37.9 |
| Grok 4.5 (high) | Current roster | 244 | 0 | 0 | 0 | 122 | 26 | 120 | 100.0 | 1458.2 | 1483.5 | 46.6 |
| ByteDance Seed2.1 Pro | Current roster | 151 | 3 | 2 | 0 | 75 | 24 | 76 | 97.4 | 1456.4 | 1421.1 | 59.1 |
| Gemini 3.1 Pro Preview | Current roster | 503 | 13 | 1 | 0 | 250 | 55 | 224 | 96.9 | 1456.4 | 1463.2 | 32.7 |
| Xiaomi MiMo V2.5 Pro | Current roster | 380 | 11 | 9 | 1 | 187 | 41 | 181 | 95.4 | 1451.0 | 1459.0 | 37.8 |
| Qwen 3.6 Max Preview | Current roster | 168 | 0 | 0 | 0 | 84 | 20 | 80 | 100.0 | 1441.9 | 1489.6 | 55.9 |
| Mistral Large 4 (high) | Current roster | 426 | 4 | 2 | 0 | 210 | 38 | 200 | 98.6 | 1432.1 | 1449.9 | 35.6 |
| ByteDance Seed2.0 Pro | Current roster | 486 | 6 | 6 | 2 | 205 | 53 | 199 | 97.2 | 1422.3 | 1455.4 | 36.1 |
| Gemini 3.7 Flash (high) | Current roster | 235 | 1 | 1 | 0 | 117 | 18 | 115 | 99.2 | 1422.2 | 1410.6 | 47.6 |
| DeepSeek V4 Pro Preview | Current roster | 256 | 0 | 0 | 0 | 128 | 34 | 121 | 100.0 | 1415.4 | 1451.5 | 45.5 |
| MiniMax-M2.7 | Current roster | 207 | 5 | 3 | 2 | 89 | 24 | 98 | 94.4 | 1400.4 | 1470.6 | 54.4 |
| Gemini 3.5 Flash | Current roster | 259 | 1 | 1 | 0 | 129 | 31 | 126 | 99.2 | 1374.8 | 1430.0 | 45.3 |
| Baidu Ernie 5.1 | Current roster | 476 | 6 | 0 | 0 | 231 | 52 | 211 | 98.3 | 1357.8 | 1400.9 | 34.0 |
| Qwen3.5-397B-A17B | Current roster | 196 | 6 | 2 | 0 | 91 | 30 | 98 | 96.0 | 1356.8 | 1445.3 | 53.8 |
| Tencent Hy3 Preview (high) | Current roster | 246 | 2 | 1 | 0 | 122 | 31 | 118 | 98.4 | 1353.9 | 1409.1 | 46.6 |
| Step 3.7 Flash (high) | Current roster | 484 | 14 | 13 | 0 | 231 | 53 | 227 | 94.8 | 1343.8 | 1389.1 | 34.0 |
| Grok 4.3 | Current roster | 177 | 1 | 0 | 0 | 88 | 25 | 86 | 98.9 | 1338.1 | 1417.3 | 54.7 |
| Mistral Medium 3.5 (high) | Current roster | 389 | 5 | 2 | 0 | 192 | 52 | 179 | 98.5 | 1310.8 | 1358.0 | 37.3 |
| Claude Sonnet 4.6 (high) | Comparison model | 288 | 12 | 1 | 2 | 139 | 32 | 147 | 93.4 | 1528.0 | 1549.5 | 43.7 |
| Claude Sonnet 4.6 (no reasoning) | Comparison model | 229 | 9 | 1 | 0 | 85 | 18 | 99 | 95.8 | 1508.6 | 1542.0 | 55.6 |
| GPT-5.4 (no reasoning) | Comparison model | 263 | 7 | 0 | 0 | 93 | 21 | 105 | 97.0 | 1461.2 | 1527.4 | 53.2 |
| Kimi K2.5 Thinking | Comparison model | 246 | 18 | 5 | 0 | 73 | 30 | 124 | 90.2 | 1419.6 | 1488.6 | 59.9 |
| Qwen 3.7 Max | Comparison model | 334 | 4 | 2 | 0 | 160 | 32 | 153 | 97.6 | 1402.0 | 1457.1 | 40.8 |
| Grok 4.20 0309 (Reasoning) | Comparison model | 173 | 3 | 2 | 0 | 49 | 17 | 64 | 96.6 | 1378.1 | 1455.3 | 72.6 |
| Grok 4.20 0309 (Non-Reasoning) | Comparison model | 76 | 4 | 3 | 0 | 36 | 12 | 40 | 92.5 | 1370.6 | 1481.2 | 84.0 |
| Xiaomi MiMo V2 Pro | Comparison model | 92 | 26 | 11 | 2 | 28 | 15 | 56 | 61.7 | 1356.9 | 1448.4 | 94.5 |
| DeepSeek V3.2 | Comparison model | 85 | 3 | 0 | 0 | 41 | 13 | 44 | 93.2 | 1329.1 | 1441.0 | 79.0 |
| Gemini 3.1 Flash-Lite Preview | Comparison model | 68 | 4 | 1 | 0 | 31 | 11 | 36 | 91.7 | 1296.8 | 1430.6 | 90.1 |
| GPT-OSS-120B | Comparison model | 230 | 0 | 0 | 0 | 112 | 26 | 113 | 100.0 | 1230.5 | 1311.3 | 48.6 |
| Baidu Ernie 5.0 | Comparison model | 34 | 0 | 0 | 0 | 16 | 6 | 17 | 100.0 | 1213.6 | 1359.2 | 121.7 |
| Mistral Large 3 | Comparison model | 123 | 3 | 0 | 0 | 57 | 11 | 62 | 95.2 | 1158.2 | 1328.2 | 67.5 |
| Llama 4 Maverick | Comparison model | 63 | 1 | 1 | 0 | 29 | 8 | 32 | 96.9 | 994.7 | 1276.4 | 93.0 |
| GPT-5.4 Mini (xhigh) | Comparison model | 2 | 0 | 0 | 0 | 0 | 1 | 1 | 100.0 | NA | NA | NA |

## Judge coverage
| Judge | Panel role | Decisions | Parse warnings | Debates | Side-swapped matchups |
| --- | --- | ---: | ---: | ---: | ---: |
| Kimi K2.6 | Current panel | 4933 | 0 | 4933 | 2490 |
| Gemini 3.1 Pro Preview | Current panel | 4131 | 0 | 4131 | 2087 |
| Qwen 3.7 Max | Current panel | 2751 | 0 | 2751 | 1389 |
| Grok 4.5 (high) | Current panel | 2589 | 0 | 2589 | 1304 |
| GPT-5.6 Sol (high) | Current panel | 2544 | 0 | 2544 | 1282 |
| Muse Spark 1.1 (high) | Current panel | 2422 | 0 | 2422 | 1226 |
| Claude Sonnet 5 (high) | Current panel | 1918 | 0 | 1918 | 965 |
| Qwen 3.6 Max Preview | Earlier panel | 2077 | 0 | 2077 | 1056 |
| Grok 4.3 | Earlier panel | 1735 | 0 | 1735 | 875 |
| GPT-5.5 (high) | Earlier panel | 1552 | 0 | 1552 | 789 |
| Muse Wonder 1.0 (high) | Earlier panel | 1132 | 1 | 1132 | 566 |
| Claude Sonnet 4.6 (high) | Earlier panel | 1117 | 0 | 1117 | 567 |
| Grok 4.7 (high) | Earlier panel | 1074 | 0 | 1074 | 537 |
| GLM-5.3 (high) | Earlier panel | 1060 | 70 | 1060 | 530 |
| DeepSeek V4 Pro 0813 (high) | Earlier panel | 1028 | 0 | 1028 | 514 |
| Kimi K3.1 Pro (high) | Earlier panel | 1020 | 2 | 1020 | 510 |
| Gemini 4 Carbon (high) | Earlier panel | 968 | 3 | 968 | 484 |
| Claude Opus 5.5 (high) | Earlier panel | 874 | 6 | 874 | 437 |
| Qwen 3.8 Max 0902 | Earlier panel | 814 | 1 | 814 | 407 |
| GPT-6 Astra (high) | Earlier panel | 686 | 0 | 686 | 343 |
| Qwen 4 Max (high) | Earlier panel | 104 | 0 | 104 | 52 |
| GPT-6.3 Astra (high) | Earlier panel | 102 | 0 | 102 | 51 |

## Technical metadata

- Evaluation scope: `judge_judge_blend_opus56_expansion_20261221a__debate_all_templates`

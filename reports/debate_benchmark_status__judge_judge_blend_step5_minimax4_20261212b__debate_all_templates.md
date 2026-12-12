# Debate Benchmark Status

This status page separates the complete stored rating graph from the public view, which hides retired or superseded identities while preserving their results in the source tables.

| Measure | Full stored graph | Public view |
| --- | ---: | ---: |
| Rated model identities | 78 | 75 |
| Side-swapped matchups represented | 5,842 | 5,585 |
| Complete matchups used for ratings | 5,763 | 5,516 |

The corpus tracks **12,320 debate artifacts** on **683 retained topics**: 12,030 completed and 290 incomplete. It contains 35,395 parsed judge decisions; 73 carry parse warnings.

Reliability records include 232 terminal model-service errors and 113 content blocks. Mean public-view availability is 96.2/100.

The published rating order follows Bradley-Terry; Glicko-2 and RD are secondary scheduling diagnostics.

## Coverage checks
- Current-roster participants missing completed debates: (none)
- Current-roster participants missing ratings: (none)
- Current judges with no decisions: (none)

## Judge Diagnostics
- mean cross-judge winner agreement: 0.646
- mean absolute presented-side margin bias by judge: 0.156

## Participant coverage
| Model | Benchmark role | Debates | Errors | Content blocks | Incomplete | Rated matchups | Opponents | Topics | Avail | BT | Glicko | RD |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Claude Fable 5.1 (high) | Current roster | 639 | 21 | 13 | 0 | 307 | 40 | 287 | 95.8 | 1697.1 | 1567.7 | 29.5 |
| Claude Fable 5 (high) | Current roster | 420 | 20 | 18 | 0 | 205 | 35 | 201 | 93.2 | 1696.5 | 1617.5 | 36.1 |
| Claude Opus 5 (high) | Current roster | 416 | 4 | 1 | 0 | 207 | 33 | 187 | 98.6 | 1695.0 | 1579.3 | 35.9 |
| GPT-6.3 Astra (high) | Current roster | 339 | 13 | 3 | 0 | 158 | 21 | 176 | 92.6 | 1690.6 | 1539.6 | 41.0 |
| Claude Fable 5.2 (high) | Current roster | 518 | 16 | 8 | 2 | 236 | 32 | 249 | 95.1 | 1685.7 | 1560.0 | 33.6 |
| Claude Opus 5.5 (high) | Current roster | 645 | 13 | 9 | 4 | 311 | 43 | 301 | 96.1 | 1672.7 | 1555.6 | 29.3 |
| Kimi K3 | Current roster | 502 | 4 | 4 | 0 | 249 | 39 | 214 | 98.8 | 1670.1 | 1578.5 | 32.8 |
| Gemini 4 Carbon (high) | Current roster | 437 | 11 | 5 | 10 | 206 | 28 | 223 | 93.4 | 1667.5 | 1554.6 | 36.0 |
| Qwen 4 Max (high) | Current roster | 425 | 15 | 7 | 2 | 201 | 31 | 221 | 93.2 | 1665.8 | 1552.3 | 36.4 |
| GPT-6.2 Astra (high) | Current roster | 386 | 20 | 2 | 0 | 179 | 25 | 203 | 94.6 | 1665.4 | 1551.5 | 38.6 |
| Gemini 4 Argon (high) | Current roster | 527 | 5 | 2 | 0 | 261 | 35 | 248 | 98.9 | 1640.5 | 1550.9 | 32.0 |
| Tencent Hy4 (high) | Current roster | 312 | 6 | 0 | 0 | 154 | 28 | 145 | 97.5 | 1636.9 | 1548.6 | 41.5 |
| Muse Wonder 1.0 (high) | Current roster | 464 | 2 | 1 | 0 | 230 | 36 | 209 | 99.1 | 1627.9 | 1544.9 | 34.1 |
| Gemini 4 Neon (high) | Current roster | 96 | 0 | 0 | 0 | 48 | 11 | 48 | 100.0 | 1620.0 | 1493.9 | 73.3 |
| Claude Opus 4.7 (high) | Current roster | 246 | 4 | 3 | 0 | 120 | 32 | 122 | 97.6 | 1618.8 | 1596.6 | 47.0 |
| GPT-5.6 Sol (high) | Current roster | 557 | 5 | 3 | 0 | 277 | 41 | 242 | 98.6 | 1616.0 | 1543.8 | 31.1 |
| Amazon Ergo 1.0 (high) | Current roster | 78 | 2 | 0 | 0 | 37 | 9 | 40 | 95.0 | 1610.8 | 1483.5 | 82.9 |
| Muse Spark 1.1 (high) | Current roster | 379 | 5 | 5 | 0 | 189 | 30 | 177 | 98.4 | 1608.3 | 1554.1 | 37.6 |
| GLM-5.3 (high) | Current roster | 411 | 5 | 3 | 0 | 203 | 39 | 199 | 98.1 | 1603.1 | 1513.7 | 36.3 |
| Claude Opus 4.8 (high) | Current roster | 331 | 11 | 1 | 0 | 165 | 31 | 144 | 96.5 | 1601.6 | 1575.2 | 40.2 |
| GPT-6 Astra (high) | Current roster | 492 | 2 | 1 | 4 | 243 | 36 | 229 | 98.4 | 1597.9 | 1511.0 | 33.2 |
| GLM-5.4 (high) | Current roster | 78 | 2 | 0 | 0 | 38 | 9 | 40 | 95.0 | 1596.7 | 1475.1 | 81.9 |
| Kimi K3.1 Pro (high) | Current roster | 460 | 6 | 6 | 8 | 224 | 38 | 234 | 96.2 | 1595.6 | 1512.5 | 34.5 |
| Grok 4.7 (high) | Current roster | 365 | 3 | 2 | 0 | 181 | 34 | 173 | 98.4 | 1588.1 | 1493.2 | 38.4 |
| MiniMax M4 (high) | Current roster | 79 | 1 | 1 | 0 | 38 | 9 | 40 | 97.5 | 1580.6 | 1479.5 | 81.9 |
| Grok 4.6 (high) | Current roster | 395 | 3 | 2 | 0 | 197 | 27 | 179 | 99.0 | 1575.8 | 1493.2 | 36.8 |
| Xiaomi MiMo V2.6 Pro (thinking) | Current roster | 340 | 19 | 6 | 5 | 159 | 31 | 163 | 89.0 | 1574.8 | 1493.5 | 40.9 |
| DeepSeek V4.1 Flash 1017 (high) | Current roster | 340 | 11 | 5 | 3 | 168 | 32 | 175 | 94.9 | 1570.9 | 1510.1 | 39.8 |
| Muse Spark 1.3 (high) | Current roster | 425 | 1 | 0 | 0 | 212 | 28 | 201 | 99.5 | 1568.6 | 1499.0 | 35.5 |
| Claude Sonnet 5 (high) | Current roster | 500 | 10 | 3 | 0 | 247 | 43 | 219 | 96.9 | 1559.0 | 1517.1 | 32.9 |
| DeepSeek V4.1 Flash (high) | Current roster | 240 | 0 | 0 | 0 | 120 | 19 | 116 | 100.0 | 1555.3 | 1488.1 | 47.0 |
| Tencent Hy4 Preview (high) | Current roster | 484 | 4 | 2 | 0 | 241 | 36 | 210 | 98.8 | 1552.5 | 1497.9 | 33.3 |
| DeepSeek V4 Pro 0813 (high) | Current roster | 484 | 2 | 2 | 0 | 240 | 41 | 214 | 99.2 | 1543.6 | 1474.8 | 33.4 |
| GLM-5.2 (max) | Current roster | 367 | 2 | 2 | 1 | 182 | 33 | 163 | 98.4 | 1533.5 | 1520.1 | 38.3 |
| Qwen 3.8 Max | Current roster | 436 | 6 | 6 | 0 | 217 | 37 | 206 | 98.2 | 1526.2 | 1465.7 | 35.1 |
| Step 5 (high) | Current roster | 67 | 13 | 13 | 0 | 28 | 9 | 40 | 70.0 | 1524.5 | 1443.2 | 94.5 |
| GPT-5.4 (high) | Current roster | 275 | 5 | 0 | 0 | 131 | 30 | 139 | 97.1 | 1516.8 | 1544.0 | 45.0 |
| Step 5 Preview (high) | Current roster | 287 | 7 | 7 | 0 | 140 | 26 | 142 | 96.6 | 1512.6 | 1470.0 | 43.5 |
| MiniMax M3.1 Flash (high) | Current roster | 182 | 4 | 4 | 0 | 88 | 27 | 93 | 96.8 | 1499.5 | 1445.4 | 54.7 |
| GPT-5.5 (high) | Current roster | 252 | 0 | 0 | 0 | 126 | 27 | 114 | 100.0 | 1498.2 | 1511.4 | 45.9 |
| GLM-5.1 | Current roster | 201 | 3 | 0 | 0 | 99 | 22 | 100 | 97.1 | 1489.0 | 1514.0 | 51.6 |
| Kimi K2.6 | Current roster | 265 | 3 | 2 | 0 | 131 | 29 | 125 | 97.8 | 1481.7 | 1497.3 | 45.0 |
| Gemini 3.8 Flash (high) | Current roster | 413 | 1 | 1 | 0 | 204 | 40 | 192 | 99.5 | 1478.1 | 1449.5 | 36.2 |
| MiniMax-M3 | Current roster | 376 | 4 | 4 | 0 | 186 | 38 | 167 | 97.9 | 1474.2 | 1472.4 | 37.9 |
| Grok 4.5 (high) | Current roster | 244 | 0 | 0 | 0 | 122 | 26 | 120 | 100.0 | 1461.2 | 1483.5 | 46.6 |
| ByteDance Seed2.1 Pro | Current roster | 151 | 3 | 2 | 0 | 75 | 24 | 76 | 97.4 | 1459.6 | 1421.1 | 59.1 |
| Gemini 3.1 Pro Preview | Current roster | 503 | 13 | 1 | 0 | 250 | 55 | 224 | 96.9 | 1459.5 | 1463.2 | 32.7 |
| Xiaomi MiMo V2.5 Pro | Current roster | 380 | 11 | 9 | 1 | 187 | 41 | 181 | 95.4 | 1454.3 | 1459.0 | 37.8 |
| Qwen 3.6 Max Preview | Current roster | 168 | 0 | 0 | 0 | 84 | 20 | 80 | 100.0 | 1444.9 | 1489.6 | 55.9 |
| Mistral Large 4 (high) | Current roster | 420 | 4 | 2 | 0 | 207 | 37 | 197 | 98.6 | 1434.1 | 1451.1 | 35.9 |
| ByteDance Seed2.0 Pro | Current roster | 486 | 6 | 6 | 2 | 205 | 53 | 199 | 97.2 | 1425.4 | 1455.4 | 36.1 |
| Gemini 3.7 Flash (high) | Current roster | 235 | 1 | 1 | 0 | 117 | 18 | 115 | 99.2 | 1425.3 | 1410.6 | 47.6 |
| DeepSeek V4 Pro Preview | Current roster | 256 | 0 | 0 | 0 | 128 | 34 | 121 | 100.0 | 1418.5 | 1451.5 | 45.5 |
| MiniMax-M2.7 | Current roster | 207 | 5 | 3 | 2 | 89 | 24 | 98 | 94.4 | 1403.4 | 1470.6 | 54.4 |
| Gemini 3.5 Flash | Current roster | 259 | 1 | 1 | 0 | 129 | 31 | 126 | 99.2 | 1377.8 | 1430.0 | 45.3 |
| Baidu Ernie 5.1 | Current roster | 476 | 6 | 0 | 0 | 231 | 52 | 211 | 98.3 | 1361.0 | 1400.9 | 34.0 |
| Qwen3.5-397B-A17B | Current roster | 196 | 6 | 2 | 0 | 91 | 30 | 98 | 96.0 | 1359.8 | 1445.3 | 53.8 |
| Tencent Hy3 Preview (high) | Current roster | 246 | 2 | 1 | 0 | 122 | 31 | 118 | 98.4 | 1357.0 | 1409.1 | 46.6 |
| Step 3.7 Flash (high) | Current roster | 475 | 13 | 12 | 0 | 227 | 51 | 222 | 95.1 | 1346.5 | 1390.8 | 34.3 |
| Grok 4.3 | Current roster | 177 | 1 | 0 | 0 | 88 | 25 | 86 | 98.9 | 1341.1 | 1417.3 | 54.7 |
| Mistral Medium 3.5 (high) | Current roster | 379 | 5 | 2 | 0 | 187 | 50 | 174 | 98.4 | 1313.0 | 1360.1 | 37.8 |
| Claude Sonnet 4.6 (high) | Comparison model | 288 | 12 | 1 | 2 | 139 | 32 | 147 | 93.4 | 1531.0 | 1549.5 | 43.7 |
| Claude Sonnet 4.6 (no reasoning) | Comparison model | 229 | 9 | 1 | 0 | 85 | 18 | 99 | 95.8 | 1511.7 | 1542.0 | 55.6 |
| GPT-5.4 (no reasoning) | Comparison model | 263 | 7 | 0 | 0 | 93 | 21 | 105 | 97.0 | 1464.3 | 1527.4 | 53.2 |
| Kimi K2.5 Thinking | Comparison model | 246 | 18 | 5 | 0 | 73 | 30 | 124 | 90.2 | 1422.6 | 1488.6 | 59.9 |
| Qwen 3.7 Max | Comparison model | 334 | 4 | 2 | 0 | 160 | 32 | 153 | 97.6 | 1405.0 | 1457.1 | 40.8 |
| Grok 4.20 0309 (Reasoning) | Comparison model | 173 | 3 | 2 | 0 | 49 | 17 | 64 | 96.6 | 1381.2 | 1455.3 | 72.6 |
| Grok 4.20 0309 (Non-Reasoning) | Comparison model | 76 | 4 | 3 | 0 | 36 | 12 | 40 | 92.5 | 1373.7 | 1481.2 | 84.0 |
| Xiaomi MiMo V2 Pro | Comparison model | 92 | 26 | 11 | 2 | 28 | 15 | 56 | 61.7 | 1359.9 | 1448.4 | 94.5 |
| DeepSeek V3.2 | Comparison model | 85 | 3 | 0 | 0 | 41 | 13 | 44 | 93.2 | 1332.1 | 1441.0 | 79.0 |
| Gemini 3.1 Flash-Lite Preview | Comparison model | 68 | 4 | 1 | 0 | 31 | 11 | 36 | 91.7 | 1299.8 | 1430.6 | 90.1 |
| GPT-OSS-120B | Comparison model | 220 | 0 | 0 | 0 | 108 | 24 | 108 | 100.0 | 1233.6 | 1314.8 | 49.5 |
| Baidu Ernie 5.0 | Comparison model | 34 | 0 | 0 | 0 | 16 | 6 | 17 | 100.0 | 1216.7 | 1359.2 | 121.7 |
| Mistral Large 3 | Comparison model | 123 | 3 | 0 | 0 | 57 | 11 | 62 | 95.2 | 1161.1 | 1328.2 | 67.5 |
| Llama 4 Maverick | Comparison model | 63 | 1 | 1 | 0 | 29 | 8 | 32 | 96.9 | 997.8 | 1276.4 | 93.0 |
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
| Claude Sonnet 4.6 (high) | Earlier panel | 1117 | 0 | 1117 | 567 |
| Muse Wonder 1.0 (high) | Earlier panel | 978 | 0 | 978 | 489 |
| GLM-5.3 (high) | Earlier panel | 914 | 63 | 914 | 457 |
| Grok 4.7 (high) | Earlier panel | 914 | 0 | 914 | 457 |
| DeepSeek V4 Pro 0813 (high) | Earlier panel | 878 | 0 | 878 | 439 |
| Kimi K3.1 Pro (high) | Earlier panel | 870 | 1 | 870 | 435 |
| Gemini 4 Carbon (high) | Earlier panel | 830 | 3 | 830 | 415 |
| Claude Opus 5.5 (high) | Earlier panel | 824 | 5 | 824 | 412 |
| Qwen 3.8 Max 0902 | Earlier panel | 766 | 1 | 766 | 383 |
| GPT-6 Astra (high) | Earlier panel | 652 | 0 | 652 | 326 |

## Technical metadata

- Evaluation scope: `judge_judge_blend_step5_minimax4_20261212b__debate_all_templates`

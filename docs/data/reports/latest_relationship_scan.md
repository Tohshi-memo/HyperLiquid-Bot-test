# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T09:52:28.929341+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8095`

## Conditions

- `news_risk_high`: News Risk is elevated.
- `macro_risk_high`: Macro Risk is elevated.
- `risk_on_high`: Risk-On score is elevated.
- `market_context_high`: Market Context is supportive.
- `polymarket_volume_spike`: Polymarket 24h volume z-score is elevated.
- `flow_alert_high`: Flow Alert score is elevated.
- `news_and_polymarket`: News Risk and Polymarket volume spike happen together.
- `risk_on_and_context`: Risk-On and Market Context are both supportive.
- `macro_and_flow`: Macro Risk and Flow Alert are elevated together.

## Top Patterns

- `news_risk_high->unknown_4h` score `910.4734` n `37` status `ready` deltaP `10.1846` edge `75.8121` maxDD `-0.2439`
- `news_risk_high->unknown_1h` score `36.2569` n `37` status `ready` deltaP `5.191` edge `3.0039` maxDD `-0.7014`
- `news_risk_high->crypto_major_4h` score `1.3927` n `37` status `ready` deltaP `17.5264` edge `0.0232` maxDD `-0.9186`
- `news_risk_high->metal_1h` score `1.1782` n `37` status `ready` deltaP `17.4179` edge `0.0036` maxDD `-0.056`
- `news_risk_high->fx_4h` score `0.9059` n `37` status `ready` deltaP `21.8647` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.8861` n `30` status `ready` deltaP `23.6458` edge `-0.0178` maxDD `-0.4321`
- `news_risk_high->commodity_4h` score `0.7832` n `37` status `ready` deltaP `21.1437` edge `-0.0074` maxDD `-0.3182`
- `news_risk_high->metal_4h` score `-0.0706` n `37` status `ready` deltaP `3.4443` edge `0.0095` maxDD `-0.0677`
- `market_context_high->commodity_1h` score `-0.1285` n `96` status `ready` deltaP `4.0107` edge `0.0085` maxDD `-0.3427`
- `news_risk_high->fx_1h` score `-0.1786` n `37` status `ready` deltaP `1.052` edge `0.0004` maxDD `-0.0917`
- `market_context_high->commodity_4h` score `-0.4264` n `84` status `ready` deltaP `4.1231` edge `0.0188` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.4961` n `96` status `ready` deltaP `0.7423` edge `-0.0036` maxDD `-0.415`
- `market_context_high->index_4h` score `-1.0882` n `84` status `ready` deltaP `-5.2773` edge `-0.0024` maxDD `-0.4881`
- `market_context_high->metal_1h` score `-1.1279` n `96` status `ready` deltaP `-2.233` edge `-0.0038` maxDD `-0.6911`
- `news_risk_high->index_4h` score `-1.2828` n `37` status `ready` deltaP `-17.7612` edge `-0.0149` maxDD `-0.159`
- `news_risk_high->crypto_major_1h` score `-1.2986` n `37` status `ready` deltaP `0.7526` edge `-0.0597` maxDD `-1.9497`
- `news_risk_high->equity_1h` score `-1.402` n `37` status `ready` deltaP `-2.0917` edge `-0.0616` maxDD `-0.9697`
- `news_risk_high->commodity_1h` score `-1.4374` n `37` status `ready` deltaP `-18.7652` edge `-0.0064` maxDD `-0.222`
- `market_context_high->index_1h` score `-1.4788` n `96` status `ready` deltaP `-9.98` edge `-0.0062` maxDD `-0.3732`
- `news_risk_high->index_1h` score `-1.5507` n `37` status `ready` deltaP `-13.8089` edge `-0.0063` maxDD `-0.1357`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T10:52:28.020225+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11768`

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

- `news_risk_high->unknown_24h` score `809.2383` n `37` status `ready` deltaP `0.6277` edge `67.4495` maxDD `-0.7064`
- `news_risk_high->unknown_1h` score `22.6456` n `72` status `ready` deltaP `-1.9294` edge `1.9276` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.9803` n `37` status `ready` deltaP `45.7539` edge `0.11` maxDD `0.0`
- `news_risk_high->metal_24h` score `1.4056` n `37` status `ready` deltaP `26.3151` edge `-0.0258` maxDD `-0.2664`
- `news_risk_high->fx_24h` score `1.3359` n `37` status `ready` deltaP `18.2444` edge `0.0193` maxDD `-0.0352`
- `news_risk_high->fx_4h` score `1.1573` n `60` status `ready` deltaP `22.5711` edge `0.0039` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.8145` n `72` status `ready` deltaP `13.7392` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2954` n `72` status `ready` deltaP `9.506` edge `-0.0019` maxDD `-0.221`
- `news_risk_high->metal_4h` score `0.0462` n `60` status `ready` deltaP `7.8659` edge `-0.0033` maxDD `-0.4576`
- `market_context_high->metal_24h` score `-0.1311` n `139` status `ready` deltaP `6.3851` edge `0.0543` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3322` n `139` status `ready` deltaP `4.56` edge `0.0057` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4281` n `139` status `ready` deltaP `2.4846` edge `0.0009` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4291` n `139` status `ready` deltaP `10.2303` edge `0.0289` maxDD `-1.5022`
- `news_risk_high->index_1h` score `-0.515` n `72` status `ready` deltaP `-5.489` edge `-0.0019` maxDD `-0.2026`
- `news_risk_high->crypto_alt_1h` score `-0.5295` n `72` status `ready` deltaP `1.497` edge `0.0207` maxDD `-3.8849`
- `news_risk_high->commodity_4h` score `-0.532` n `60` status `ready` deltaP `1.2601` edge `0.0086` maxDD `-1.1501`
- `market_context_high->commodity_4h` score `-0.5661` n `139` status `ready` deltaP `9.0059` edge `-0.0017` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6221` n `139` status `ready` deltaP `0.21` edge `-0.0021` maxDD `-0.4246`
- `news_risk_high->crypto_alt_4h` score `-0.7998` n `60` status `ready` deltaP `9.1057` edge `0.0367` maxDD `-11.3292`
- `market_context_high->index_4h` score `-0.8245` n `139` status `ready` deltaP `-1.0364` edge `0.0089` maxDD `-0.9491`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T11:07:45.305171+00:00`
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

- `news_risk_high->unknown_24h` score `805.9587` n `37` status `ready` deltaP `0.6277` edge `67.1762` maxDD `-0.7064`
- `news_risk_high->unknown_1h` score `22.2493` n `73` status `ready` deltaP `-1.6631` edge `1.8928` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.9803` n `37` status `ready` deltaP `45.7539` edge `0.11` maxDD `0.0`
- `news_risk_high->metal_24h` score `1.3906` n `37` status `ready` deltaP `26.1418` edge `-0.0259` maxDD `-0.2664`
- `news_risk_high->fx_24h` score `1.322` n `37` status `ready` deltaP `18.0711` edge `0.0193` maxDD `-0.0352`
- `news_risk_high->fx_4h` score `1.1923` n `61` status `ready` deltaP `23.0083` edge `0.0039` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.8553` n `73` status `ready` deltaP `14.2339` edge `0.0022` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.3152` n `73` status `ready` deltaP `9.87` edge `-0.0018` maxDD `-0.221`
- `news_risk_high->metal_4h` score `0.0747` n `61` status `ready` deltaP `8.3691` edge `-0.003` maxDD `-0.4576`
- `market_context_high->metal_24h` score `-0.1462` n `139` status `ready` deltaP `6.2118` edge `0.0542` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.34` n `139` status `ready` deltaP `4.4103` edge `0.0057` maxDD `-0.9622`
- `market_context_high->index_24h` score `-0.4298` n `139` status `ready` deltaP `10.2303` edge `0.0288` maxDD `-1.5022`
- `market_context_high->index_1h` score `-0.4359` n `139` status `ready` deltaP `2.3349` edge `0.0009` maxDD `-0.7879`
- `news_risk_high->crypto_alt_1h` score `-0.4728` n `73` status `ready` deltaP `2.0322` edge `0.0244` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.4805` n `73` status `ready` deltaP `-4.8396` edge `-0.0018` maxDD `-0.2026`
- `market_context_high->commodity_4h` score `-0.5574` n `139` status `ready` deltaP `9.1584` edge `-0.0016` maxDD `-2.8067`
- `news_risk_high->commodity_4h` score `-0.5693` n `61` status `ready` deltaP `0.7023` edge `0.008` maxDD `-1.1873`
- `market_context_high->fx_1h` score `-0.6221` n `139` status `ready` deltaP `0.21` edge `-0.0021` maxDD `-0.4246`
- `news_risk_high->crypto_major_1h` score `-0.7656` n `73` status `ready` deltaP `1.3289` edge `-0.0078` maxDD `-5.2699`
- `market_context_high->index_4h` score `-0.8245` n `139` status `ready` deltaP `-1.0364` edge `0.0089` maxDD `-0.9491`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

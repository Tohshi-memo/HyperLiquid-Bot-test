# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T03:52:27.937077+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11918`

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

- `news_risk_high->unknown_1h` score `4.0358` n `58` status `ready` deltaP `0.573` edge `0.3601` maxDD `-1.2083`
- `news_risk_high->crypto_alt_4h` score `3.5505` n `47` status `ready` deltaP `22.0355` edge `0.2214` maxDD `-3.461`
- `news_risk_high->fx_1h` score `1.2085` n `58` status `ready` deltaP `18.5887` edge `0.0026` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.7768` n `47` status `ready` deltaP `23.1026` edge `0.0035` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.7472` n `47` status `ready` deltaP `15.0363` edge `-0.0006` maxDD `-0.3232`
- `news_risk_high->crypto_alt_1h` score `0.7006` n `58` status `ready` deltaP `8.3213` edge `0.0549` maxDD `-1.4929`
- `news_risk_high->commodity_4h` score `0.5339` n `47` status `ready` deltaP `10.9659` edge `0.0179` maxDD `-0.721`
- `market_context_high->metal_24h` score `0.2841` n `139` status `ready` deltaP `11.0644` edge `0.0577` maxDD `-3.6233`
- `news_risk_high->crypto_major_4h` score `0.2677` n `47` status `ready` deltaP `14.2741` edge `0.103` maxDD `-8.7737`
- `news_risk_high->metal_1h` score `0.1007` n `58` status `ready` deltaP `5.9261` edge `-0.003` maxDD `-0.221`
- `market_context_high->metal_1h` score `-0.3167` n `139` status `ready` deltaP `4.8594` edge `0.0057` maxDD `-0.9622`
- `market_context_high->index_24h` score `-0.4298` n `139` status `ready` deltaP `10.2303` edge `0.0288` maxDD `-1.5022`
- `market_context_high->index_1h` score `-0.4359` n `139` status `ready` deltaP `2.3349` edge `0.0009` maxDD `-0.7879`
- `market_context_high->fx_1h` score `-0.5023` n `139` status `ready` deltaP `1.707` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.574` n `139` status `ready` deltaP `8.8535` edge `-0.0017` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.9061` n `139` status `ready` deltaP `-2.5608` edge `0.0086` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-0.9639` n `139` status `ready` deltaP `0.1886` edge `0.0085` maxDD `-2.3332`
- `news_risk_high->crypto_major_1h` score `-1.0095` n `58` status `ready` deltaP `-0.0723` edge `-0.0323` maxDD `-5.0651`
- `market_context_high->commodity_1h` score `-1.0278` n `139` status `ready` deltaP `-2.3145` edge `-0.0098` maxDD `-2.19`
- `news_risk_high->index_1h` score `-1.2519` n `58` status `ready` deltaP `-11.0985` edge `-0.0028` maxDD `-0.2026`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

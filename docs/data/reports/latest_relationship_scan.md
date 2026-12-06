# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T07:07:29.962554+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4379`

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

- `market_context_high->unknown_4h` score `976.2863` n `51` status `ready` deltaP `3.6585` edge `81.3328` maxDD `0.0`
- `market_context_high->unknown_1h` score `229.6706` n `51` status `ready` deltaP `3.8628` edge `19.1221` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `69.0414` n `51` status `ready` deltaP `71.5278` edge `5.2766` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.1211` n `51` status `ready` deltaP `67.0139` edge `4.48` maxDD `0.0`
- `market_context_high->equity_24h` score `29.0592` n `51` status `ready` deltaP `39.9306` edge `2.1554` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.462` n `51` status `ready` deltaP `48.1229` edge `1.693` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.5164` n `51` status `ready` deltaP `42.9191` edge `1.3147` maxDD `-3.2901`
- `news_risk_high->crypto_major_4h` score `17.2928` n `48` status `ready` deltaP `39.1768` edge `1.2431` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `13.2005` n `48` status `ready` deltaP `34.0955` edge `0.9309` maxDD `-1.9862`
- `market_context_high->equity_4h` score `7.8497` n `51` status `ready` deltaP `34.8607` edge `0.4496` maxDD `-1.229`
- `market_context_high->index_24h` score `6.6449` n `51` status `ready` deltaP `44.2708` edge `0.2586` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.0437` n `51` status `ready` deltaP `39.4914` edge `0.6039` maxDD `-3.3879`
- `news_risk_high->commodity_4h` score `3.7397` n `48` status `ready` deltaP `44.3089` edge `0.0405` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.1685` n `48` status `ready` deltaP `38.2113` edge `0.0276` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `3.0281` n `53` status `ready` deltaP `12.2924` edge `0.2988` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.0395` n `51` status `ready` deltaP `20.5255` edge `0.0608` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8857` n `51` status `ready` deltaP `10.5906` edge `0.2915` maxDD `-6.9613`
- `news_risk_high->crypto_alt_1h` score `1.7327` n `53` status `ready` deltaP `6.7224` edge `0.1959` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.4852` n `48` status `ready` deltaP `22.2053` edge `0.0107` maxDD `-0.1305`
- `market_context_high->crypto_alt_1h` score `1.3997` n `51` status `ready` deltaP `6.8334` edge `0.2304` maxDD `-5.387`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

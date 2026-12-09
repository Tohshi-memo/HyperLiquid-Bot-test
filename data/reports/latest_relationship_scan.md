# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T14:37:31.336707+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9350`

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

- `news_risk_high->crypto_major_24h` score `90.237` n `50` status `ready` deltaP `55.1944` edge `7.3104` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `73.4632` n `50` status `ready` deltaP `48.0` edge `5.8309` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `23.4685` n `31` status `ready` deltaP `53.5061` edge `1.599` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.9797` n `50` status `ready` deltaP `46.2569` edge `1.3738` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.8899` n `50` status `ready` deltaP `31.5061` edge `1.0898` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.7045` n `50` status `ready` deltaP `31.8293` edge `0.8428` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `11.1273` n `31` status `ready` deltaP `32.4745` edge `0.7615` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.3083` n `50` status `ready` deltaP `40.4028` edge `0.3886` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.09` n `50` status `ready` deltaP `51.7222` edge `0.1769` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.8775` n `50` status `ready` deltaP `51.125` edge `0.1532` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.2255` n `31` status `ready` deltaP `17.6598` edge `0.3464` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2036` n `50` status `ready` deltaP `45.128` edge `0.0737` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7683` n `50` status `ready` deltaP `11.1437` edge `0.2848` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3902` n `50` status `ready` deltaP `30.3415` edge `0.0152` maxDD `-0.1304`
- `market_context_high->equity_4h` score `1.9871` n `31` status `ready` deltaP `16.3454` edge `0.109` maxDD `-1.8569`
- `market_context_high->fx_4h` score `1.8833` n `31` status `ready` deltaP `23.7609` edge `0.0297` maxDD `-0.1598`
- `news_risk_high->equity_4h` score `1.8019` n `50` status `ready` deltaP `7.8293` edge `0.1567` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.7712` n `50` status `ready` deltaP `7.5928` edge `0.1933` maxDD `-6.039`
- `market_context_high->index_4h` score `1.6865` n `31` status `ready` deltaP `20.6382` edge `0.0212` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.527` n `50` status `ready` deltaP `22.0366` edge `0.0153` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T05:37:28.109486+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8868`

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

- `market_context_high->unknown_24h` score `785.5456` n `48` status `ready` deltaP `4.3403` edge `65.4332` maxDD `0.0`
- `news_risk_high->unknown_4h` score `751.4629` n `39` status `ready` deltaP `2.6736` edge `62.6113` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `386.9293` n `48` status `ready` deltaP `10.3659` edge `32.175` maxDD `0.0`
- `market_context_high->unknown_1h` score `165.9253` n `48` status `ready` deltaP `2.9192` edge `13.8147` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `27.0654` n `39` status `ready` deltaP `-3.352` edge `2.2875` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `19.1909` n `48` status `ready` deltaP `38.5417` edge `1.4083` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.6939` n `48` status `ready` deltaP `34.2014` edge `1.357` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `8.9067` n `48` status `ready` deltaP `24.6527` edge `1.0558` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.786` n `39` status `ready` deltaP `43.0689` edge `0.3527` maxDD `-0.4321`
- `market_context_high->crypto_alt_4h` score `2.7212` n `48` status `ready` deltaP `11.687` edge `0.2353` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.6874` n `48` status `ready` deltaP `36.8056` edge `0.1237` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.6193` n `48` status `ready` deltaP `31.9613` edge `0.0265` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.5041` n `48` status `ready` deltaP `23.6111` edge `0.2179` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.296` n `48` status `ready` deltaP `20.5793` edge `0.0764` maxDD `-0.1143`
- `market_context_high->fx_24h` score `2.0108` n `48` status `ready` deltaP `24.6528` edge `0.0404` maxDD `-0.3081`
- `news_risk_high->metal_4h` score `1.9374` n `39` status `ready` deltaP `23.6242` edge `0.0381` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.8513` n `48` status `ready` deltaP `16.4047` edge `0.0875` maxDD `-2.0741`
- `market_context_high->crypto_major_4h` score `1.1714` n `48` status `ready` deltaP `3.4045` edge `0.393` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `1.0757` n `39` status `ready` deltaP `17.8588` edge `0.0052` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `1.0072` n `39` status `ready` deltaP `17.9957` edge `0.0423` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

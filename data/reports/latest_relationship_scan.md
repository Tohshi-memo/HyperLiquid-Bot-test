# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T05:52:26.247910+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6101`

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

- `news_risk_high->unknown_4h` score `948.8702` n `39` status `ready` deltaP `5.5699` edge `79.0426` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `613.5798` n `31` status `ready` deltaP `3.4722` edge `51.1085` maxDD `0.0`
- `news_risk_high->unknown_24h` score `564.6207` n `39` status `ready` deltaP `-4.2201` edge `47.0896` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `229.102` n `36` status `ready` deltaP `4.2914` edge `19.0824` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `14.565` n `39` status `ready` deltaP `8.1376` edge `1.1766` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.5931` n `31` status `ready` deltaP `19.5788` edge `0.7349` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.747` n `31` status `ready` deltaP `15.933` edge `0.5343` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.3581` n `31` status `ready` deltaP `35.8087` edge `0.2176` maxDD `-0.1186`
- `market_context_high->crypto_alt_1h` score `2.8739` n `36` status `ready` deltaP `29.2748` edge `0.0654` maxDD `-0.6858`
- `market_context_high->metal_24h` score `2.7687` n `31` status `ready` deltaP `22.4855` edge `0.1226` maxDD `-1.6753`
- `market_context_high->equity_24h` score `2.5554` n `31` status `ready` deltaP `18.246` edge `0.1765` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.3716` n `31` status `ready` deltaP `27.5202` edge `0.0387` maxDD `-0.2963`
- `market_context_high->commodity_4h` score `1.4851` n `36` status `ready` deltaP `11.416` edge `0.0798` maxDD `-0.2387`
- `market_context_high->commodity_1h` score `1.4262` n `36` status `ready` deltaP `16.3673` edge `0.0315` maxDD `-0.4077`
- `news_risk_high->commodity_24h` score `1.133` n `39` status `ready` deltaP `22.4092` edge `0.0221` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.0889` n `39` status `ready` deltaP `17.8588` edge `0.0063` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `0.9796` n `39` status `ready` deltaP `16.9169` edge `0.003` maxDD `-0.0649`
- `news_risk_high->metal_1h` score `0.221` n `39` status `ready` deltaP `8.2259` edge `-0.0008` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.1109` n `39` status `ready` deltaP `6.7152` edge `0.0026` maxDD `-0.3182`
- `market_context_high->equity_4h` score `0.0374` n `36` status `ready` deltaP `-9.9763` edge `0.1449` maxDD `-1.2215`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

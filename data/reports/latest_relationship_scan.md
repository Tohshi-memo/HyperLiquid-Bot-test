# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T14:52:36.775687+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6105`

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

- `news_risk_high->crypto_major_24h` score `91.8397` n `53` status `ready` deltaP `59.9294` edge `7.4952` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `73.5156` n `53` status `ready` deltaP `49.9722` edge `5.8403` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `19.3908` n `53` status `ready` deltaP `43.9063` edge `1.3404` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.7071` n `53` status `ready` deltaP `34.3707` edge `1.143` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3895` n `53` status `ready` deltaP `31.1321` edge `0.8212` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.2996` n `53` status `ready` deltaP `38.6351` edge `0.4011` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.9227` n `53` status `ready` deltaP `49.9918` edge `0.1745` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.9358` n `53` status `ready` deltaP `41.7655` edge `0.0738` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.2891` n `53` status `ready` deltaP `36.9347` edge `0.0321` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0126` n `53` status `ready` deltaP `37.1923` edge `0.0214` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9646` n `53` status `ready` deltaP `11.8433` edge `0.2965` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.439` n `53` status `ready` deltaP `5.2254` edge `0.1814` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3321` n `53` status `ready` deltaP `20.6512` edge `0.0083` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3209` n `53` status `ready` deltaP `17.563` edge `0.0199` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `1.1149` n `53` status `ready` deltaP `5.4217` edge `0.1155` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.0918` n `53` status `ready` deltaP `4.4769` edge `0.0047` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1964` n `53` status `ready` deltaP `2.0224` edge `0.0014` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.4354` n `53` status `ready` deltaP `-0.5536` edge `0.0251` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6672` n `53` status `ready` deltaP `-5.4655` edge `-0.0028` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1202` n `53` status `ready` deltaP `-2.6455` edge `0.0132` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

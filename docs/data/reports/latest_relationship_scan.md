# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T13:52:29.465553+00:00`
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

- `news_risk_high->crypto_major_24h` score `92.0013` n `53` status `ready` deltaP `60.4493` edge `7.5052` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `73.7341` n `53` status `ready` deltaP `50.3188` edge `5.8562` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `19.7496` n `53` status `ready` deltaP `43.9063` edge `1.3703` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.6901` n `53` status `ready` deltaP `34.2183` edge `1.1426` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.2879` n `53` status `ready` deltaP `30.5223` edge `0.8168` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.1793` n `53` status `ready` deltaP `37.9418` edge `0.3957` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.9287` n `53` status `ready` deltaP `49.9918` edge `0.175` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.897` n `53` status `ready` deltaP `41.4606` edge `0.0726` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.2007` n `53` status `ready` deltaP `36.4148` edge `0.0282` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0004` n `53` status `ready` deltaP `37.0398` edge `0.0214` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.937` n `53` status `ready` deltaP `11.8433` edge `0.2942` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4042` n `53` status `ready` deltaP `5.2254` edge `0.1785` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3405` n `53` status `ready` deltaP `20.6512` edge `0.009` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2478` n `53` status `ready` deltaP `16.9642` edge `0.0178` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.9113` n `53` status `ready` deltaP `4.8119` edge `0.1026` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1445` n `53` status `ready` deltaP `5.0757` edge `0.0051` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1509` n `53` status `ready` deltaP `2.4715` edge `0.0022` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.5565` n `53` status `ready` deltaP `-1.1524` edge `0.019` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6851` n `53` status `ready` deltaP `-5.7649` edge `-0.0031` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1155` n `53` status `ready` deltaP `-2.6455` edge `0.0138` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

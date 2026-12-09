# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T03:52:25.778416+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5866`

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

- `news_risk_high->crypto_major_24h` score `90.375` n `53` status `ready` deltaP `55.1953` edge `7.4047` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `71.842` n `53` status `ready` deltaP `43.9924` edge `5.7407` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `17.1754` n `53` status `ready` deltaP `39.4785` edge `1.1853` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.7739` n `53` status `ready` deltaP `34.9805` edge `1.1445` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.5707` n `53` status `ready` deltaP `32.0467` edge `0.8302` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.3468` n `53` status `ready` deltaP `39.1051` edge `0.4019` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.4918` n `53` status `ready` deltaP `45.925` edge `0.1657` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.1018` n `53` status `ready` deltaP `45.509` edge `0.126` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.2141` n `53` status `ready` deltaP `44.5094` edge `0.0787` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.9646` n `53` status `ready` deltaP `11.8433` edge `0.2965` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7349` n `53` status `ready` deltaP `33.9911` edge `0.0196` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.5852` n `53` status `ready` deltaP `6.2733` edge `0.1866` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.5179` n `53` status `ready` deltaP `22.328` edge `0.0126` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.449` n `53` status `ready` deltaP `19.06` edge `0.0206` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.9915` n `53` status `ready` deltaP `4.6595` edge `0.1103` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1385` n `53` status `ready` deltaP `5.0757` edge `0.0046` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2886` n `53` status `ready` deltaP `0.9745` edge `0.0007` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.3192` n `53` status `ready` deltaP `0.3446` edge `0.0288` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6469` n `53` status `ready` deltaP `-5.1661` edge `-0.0022` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.6689` n `53` status `ready` deltaP `-10.5281` edge `-0.0046` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

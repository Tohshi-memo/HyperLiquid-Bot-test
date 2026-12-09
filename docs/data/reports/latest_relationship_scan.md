# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T00:52:24.474026+00:00`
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

- `news_risk_high->crypto_major_24h` score `90.8346` n `53` status `ready` deltaP `56.4106` edge `7.4349` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `71.7771` n `53` status `ready` deltaP `43.6452` edge `5.7376` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.6109` n `53` status `ready` deltaP `38.4368` edge `1.1452` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.4456` n `53` status `ready` deltaP `33.4561` edge `1.1273` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.2193` n `53` status `ready` deltaP `30.3699` edge `0.8121` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4877` n `53` status `ready` deltaP `40.1467` edge `0.4067` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.4743` n `53` status `ready` deltaP `45.7514` edge `0.1654` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.5428` n `53` status `ready` deltaP `43.4257` edge `0.0933` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.0318` n `53` status `ready` deltaP `42.6801` edge `0.0757` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.8239` n `53` status `ready` deltaP `35.0581` edge `0.0199` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8135` n `53` status `ready` deltaP `11.0948` edge `0.2889` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.403` n `53` status `ready` deltaP `5.2254` edge `0.1784` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.37` n `53` status `ready` deltaP `18.1618` edge `0.02` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.3423` n `53` status `ready` deltaP `21.1085` edge `0.0061` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `1.0419` n `53` status `ready` deltaP `4.6595` edge `0.1145` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1109` n `53` status `ready` deltaP `4.7763` edge `0.0043` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2826` n `53` status `ready` deltaP `1.1242` edge `0.0002` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.2904` n `53` status `ready` deltaP `0.3446` edge `0.0312` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6103` n `53` status `ready` deltaP `-4.5673` edge `-0.0015` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.5177` n `53` status `ready` deltaP `-8.4448` edge `0.0009` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

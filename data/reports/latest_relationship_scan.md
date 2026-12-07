# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T20:52:42.613713+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6132`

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

- `news_risk_high->crypto_major_24h` score `90.3383` n `53` status `ready` deltaP `57.6764` edge `7.3851` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.0543` n `53` status `ready` deltaP `58.2911` edge `5.9964` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `21.7505` n `53` status `ready` deltaP `45.2928` edge `1.5278` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.1265` n `53` status `ready` deltaP `33.2185` edge `1.1023` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3445` n `53` status `ready` deltaP `31.6648` edge `0.8139` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.4427` n `53` status `ready` deltaP `46.5256` edge `0.1576` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `3.4105` n `53` status `ready` deltaP `26.1567` edge `0.1602` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.3751` n `53` status `ready` deltaP `39.0914` edge `0.0449` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.949` n `53` status `ready` deltaP `36.3517` edge `0.0217` maxDD `-0.1304`
- `news_risk_high->metal_24h` score `2.8098` n `53` status `ready` deltaP `33.9884` edge `0.0118` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `2.7462` n `53` status `ready` deltaP `11.8433` edge `0.2783` maxDD `-8.2723`
- `news_risk_high->equity_4h` score `1.8766` n `53` status `ready` deltaP `4.4284` edge `0.1856` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.3466` n `53` status `ready` deltaP `5.2254` edge `0.1737` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2541` n `53` status `ready` deltaP `19.9765` edge `0.0063` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.0369` n `53` status `ready` deltaP `15.0181` edge `0.0132` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1421` n `53` status `ready` deltaP `5.0757` edge `0.0049` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `-0.1787` n `53` status `ready` deltaP `-0.1045` edge `0.0435` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.2731` n `53` status `ready` deltaP `1.2739` edge `0.0` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.6586` n `53` status `ready` deltaP `-5.3158` edge `-0.0027` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.2127` n `53` status `ready` deltaP `-4.7252` edge `0.0152` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

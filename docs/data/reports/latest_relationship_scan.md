# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T09:37:31.223620+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `7585`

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

- `news_risk_high->crypto_major_24h` score `94.59` n `50` status `ready` deltaP `58.6667` edge `7.65` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `75.0496` n `50` status `ready` deltaP `48.0` edge `5.9631` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `18.7409` n `50` status `ready` deltaP `43.1319` edge `1.2914` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.7102` n `50` status `ready` deltaP `33.9451` edge `1.1419` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.8335` n `50` status `ready` deltaP `32.2866` edge `0.8505` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4458` n `50` status `ready` deltaP `40.5764` edge `0.3989` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.8542` n `50` status `ready` deltaP `49.4653` edge `0.1723` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.3798` n `50` status `ready` deltaP `49.3889` edge `0.1233` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.2836` n `50` status `ready` deltaP `45.7378` edge `0.0763` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.9997` n `50` status `ready` deltaP `12.0419` edge `0.2981` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.6809` n `50` status `ready` deltaP `33.3902` edge `0.0191` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.7544` n `50` status `ready` deltaP `7.2934` edge `0.1939` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.5551` n `50` status `ready` deltaP `7.2195` edge `0.1402` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.403` n `50` status `ready` deltaP `21.7317` edge `0.007` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3319` n `50` status `ready` deltaP `17.7305` edge `0.0197` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.2321` n `50` status `ready` deltaP `6.0958` edge `0.0056` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `-0.0397` n `50` status `ready` deltaP `2.3533` edge `0.0387` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.3172` n `50` status `ready` deltaP `0.5569` edge `0.0011` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.6283` n `50` status `ready` deltaP `-4.8982` edge `-0.0016` maxDD `-0.7041`
- `news_risk_high->index_4h` score `-1.0399` n `50` status `ready` deltaP `-3.2561` edge `-0.0044` maxDD `-1.5772`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

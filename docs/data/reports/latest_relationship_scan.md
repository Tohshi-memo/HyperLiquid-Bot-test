# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T14:22:26.895851+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.9136` n `53` status `ready` deltaP `60.1027` edge `7.5002` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `73.6255` n `53` status `ready` deltaP `50.1455` edge `5.8483` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `19.5972` n `53` status `ready` deltaP `43.9063` edge `1.3576` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.6781` n `53` status `ready` deltaP `34.2183` edge `1.1416` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3267` n `53` status `ready` deltaP `30.8272` edge `0.818` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.2407` n `53` status `ready` deltaP `38.2885` edge `0.3985` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.9287` n `53` status `ready` deltaP `49.9918` edge `0.175` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.9176` n `53` status `ready` deltaP `41.613` edge `0.0733` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.2524` n `53` status `ready` deltaP `36.7614` edge `0.0302` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0004` n `53` status `ready` deltaP `37.0398` edge `0.0214` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.943` n `53` status `ready` deltaP `11.8433` edge `0.2947` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4138` n `53` status `ready` deltaP `5.2254` edge `0.1793` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3381` n `53` status `ready` deltaP `20.6512` edge `0.0088` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2861` n `53` status `ready` deltaP `17.2636` edge `0.019` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `1.0065` n `53` status `ready` deltaP `5.1168` edge `0.1085` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1181` n `53` status `ready` deltaP `4.7763` edge `0.0049` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1652` n `53` status `ready` deltaP `2.3218` edge `0.002` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.499` n `53` status `ready` deltaP `-0.853` edge `0.0218` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6672` n `53` status `ready` deltaP `-5.4655` edge `-0.0028` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1171` n `53` status `ready` deltaP `-2.6455` edge `0.0136` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

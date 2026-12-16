# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T06:22:29.626317+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8553`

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

- `market_context_high->unknown_24h` score `811.3489` n `39` status `ready` deltaP `4.8611` edge `67.58` maxDD `0.0`
- `news_risk_high->unknown_4h` score `755.4425` n `39` status `ready` deltaP `2.0638` edge `62.947` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `479.8817` n `39` status `ready` deltaP `9.7561` edge `39.9251` maxDD `0.0`
- `market_context_high->unknown_1h` score `263.8795` n `39` status `ready` deltaP `5.4622` edge `21.9606` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `26.9403` n `39` status `ready` deltaP `-2.8312` edge `2.2736` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `20.1569` n `39` status `ready` deltaP `37.687` edge `1.4945` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.844` n `39` status `ready` deltaP `40.4781` edge `1.3344` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `11.7267` n `39` status `ready` deltaP `32.3852` edge `1.3658` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.959` n `39` status `ready` deltaP `43.5898` edge `0.3714` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.1941` n `39` status `ready` deltaP `43.296` edge `0.1454` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.5999` n `39` status `ready` deltaP `23.5721` edge `0.1021` maxDD `-2.0741`
- `market_context_high->fx_4h` score `2.1171` n `39` status `ready` deltaP `27.0482` edge `0.0174` maxDD `-0.0372`
- `market_context_high->metal_24h` score `1.966` n `39` status `ready` deltaP `16.5332` edge `0.1961` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `1.6071` n `39` status `ready` deltaP `20.5754` edge `0.0309` maxDD `-0.0649`
- `market_context_high->metal_4h` score `1.2784` n `39` status `ready` deltaP `18.0113` edge `0.066` maxDD `-0.108`
- `market_context_high->commodity_24h` score `1.0047` n `39` status `ready` deltaP `20.5129` edge `0.1487` maxDD `-7.532`
- `news_risk_high->fx_4h` score `0.9687` n `39` status `ready` deltaP `16.7918` edge `0.0034` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8748` n `39` status `ready` deltaP `15.4042` edge `0.0426` maxDD `-0.3182`
- `market_context_high->fx_24h` score `0.6901` n `39` status `ready` deltaP `16.6133` edge `0.0149` maxDD `-0.3081`
- `market_context_high->fx_1h` score `0.4848` n `39` status `ready` deltaP `12.1373` edge `0.003` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

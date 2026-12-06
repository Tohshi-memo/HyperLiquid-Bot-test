# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T09:52:23.101948+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `56`

- Symbol pattern count: `5095`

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

- `market_context_high->unknown_4h` score `690.6101` n `40` status `ready` deltaP `4.1159` edge `57.5234` maxDD `0.0`
- `market_context_high->unknown_1h` score `229.5879` n `40` status `ready` deltaP `3.0838` edge `19.1204` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `69.804` n `40` status `ready` deltaP `72.5694` edge `5.3332` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `61.2431` n `40` status `ready` deltaP `67.7083` edge `4.6522` maxDD `0.0`
- `market_context_high->equity_24h` score `30.3836` n `40` status `ready` deltaP `41.3194` edge `2.2565` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `27.904` n `40` status `ready` deltaP `55.4268` edge `1.9609` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `22.3678` n `40` status `ready` deltaP `50.4573` edge `1.5276` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.6663` n `53` status `ready` deltaP `35.2853` edge `1.1335` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.8401` n `53` status `ready` deltaP `31.5894` edge `0.8557` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.1363` n `40` status `ready` deltaP `33.0208` edge `0.7169` maxDD `-3.3879`
- `market_context_high->equity_4h` score `9.2945` n `40` status `ready` deltaP `39.9695` edge `0.5169` maxDD `-0.0388`
- `market_context_high->crypto_major_1h` score `6.9918` n `40` status `ready` deltaP `22.1407` edge `0.5031` maxDD `-2.7775`
- `market_context_high->index_24h` score `6.686` n `40` status `ready` deltaP `46.1806` edge `0.2493` maxDD `0.0`
- `market_context_high->crypto_alt_1h` score `5.4752` n `40` status `ready` deltaP `17.3952` edge `0.3881` maxDD `-1.8238`
- `news_risk_high->commodity_4h` score `3.2589` n `53` status `ready` deltaP `38.8691` edge `0.0367` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.1922` n `53` status `ready` deltaP `38.7167` edge `0.0262` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7559` n `53` status `ready` deltaP `11.2445` edge `0.2831` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.3095` n `40` status `ready` deltaP `22.7744` edge `0.0683` maxDD `-0.214`
- `market_context_high->commodity_4h` score `1.7565` n `40` status `ready` deltaP `13.9634` edge `0.0962` maxDD `-1.0997`
- `market_context_high->equity_1h` score `1.4489` n `40` status `ready` deltaP `13.3084` edge `0.0951` maxDD `-3.0464`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

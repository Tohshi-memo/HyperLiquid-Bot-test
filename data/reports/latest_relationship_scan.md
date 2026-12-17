# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T11:52:27.528452+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8790`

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

- `market_context_high->unknown_24h` score `1051.208` n `31` status `ready` deltaP `3.8194` edge `87.5752` maxDD `0.0`
- `news_risk_high->unknown_4h` score `857.5716` n `39` status `ready` deltaP `4.5028` edge `71.4415` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `633.0533` n `39` status `ready` deltaP `-3.8729` edge `52.79` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `304.7908` n `33` status `ready` deltaP `9.1648` edge `25.3444` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `216.8296` n `33` status `ready` deltaP `5.5072` edge `18.0516` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `15.323` n `31` status `ready` deltaP `26.5233` edge `1.1661` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.0574` n `31` status `ready` deltaP `24.6135` edge `1.0023` maxDD `-4.5951`
- `market_context_high->equity_24h` score `6.9123` n `31` status `ready` deltaP `23.6279` edge `0.5037` maxDD `-5.1486`
- `market_context_high->metal_24h` score `4.0278` n `31` status `ready` deltaP `27.6938` edge `0.1928` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `3.9818` n `31` status `ready` deltaP `39.4266` edge `0.2827` maxDD `-2.1381`
- `market_context_high->index_24h` score `3.1945` n `31` status `ready` deltaP `31.6869` edge `0.0795` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `3.116` n `39` status `ready` deltaP `32.4787` edge `0.2092` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.6152` n `33` status `ready` deltaP `26.3201` edge `0.0655` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.4815` n `39` status `ready` deltaP `19.9656` edge `0.0245` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.2669` n `33` status `ready` deltaP `16.6852` edge `0.0915` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.179` n `39` status `ready` deltaP `18.9259` edge `0.0067` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0448` n `33` status `ready` deltaP `18.3134` edge `0.0343` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.6259` n `33` status `ready` deltaP `11.8071` edge `0.0309` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.3964` n `39` status `ready` deltaP `9.4591` edge `0.0209` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.3278` n `39` status `ready` deltaP `9.2738` edge `0.0059` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

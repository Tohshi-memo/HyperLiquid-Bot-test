# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T12:37:32.781859+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9845`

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

- `market_context_high->unknown_24h` score `874.8827` n `33` status `ready` deltaP `2.0833` edge `72.893` maxDD `0.0`
- `market_context_high->unknown_4h` score `434.1667` n `33` status `ready` deltaP `3.2197` edge `36.1696` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `78.4115` n `46` status `ready` deltaP `5.1549` edge `6.5153` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `69.636` n `46` status `ready` deltaP `48.0903` edge `5.4824` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `50.325` n `46` status `ready` deltaP `35.2431` edge `3.9588` maxDD `0.0`
- `market_context_high->equity_24h` score `27.2954` n `33` status `ready` deltaP `40.2778` edge `2.0061` maxDD `0.0`
- `news_risk_high->equity_24h` score `14.8852` n `46` status `ready` deltaP `33.7561` edge `1.0326` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `14.6129` n `33` status `ready` deltaP `39.8235` edge `0.98` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `10.8531` n `46` status `ready` deltaP `30.6667` edge `0.7389` maxDD `-2.1139`
- `news_risk_high->commodity_24h` score `8.5457` n `46` status `ready` deltaP `47.1845` edge `0.4465` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3735` n `46` status `ready` deltaP `58.0692` edge `0.3149` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.3415` n `33` status `ready` deltaP `32.2128` edge `0.4874` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `5.7625` n `46` status `ready` deltaP `25.6694` edge `0.3887` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.1018` n `46` status `ready` deltaP `53.1945` edge `0.0833` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.7627` n `46` status `ready` deltaP `37.7567` edge `0.15` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.1702` n `33` status `ready` deltaP `23.1661` edge `0.2438` maxDD `-2.0577`
- `news_risk_high->fx_4h` score `2.5207` n `46` status `ready` deltaP `31.7338` edge `0.0166` maxDD `-0.1146`
- `market_context_high->fx_24h` score `2.5063` n `33` status `ready` deltaP `30.9659` edge `0.0396` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `2.5021` n `33` status `ready` deltaP `8.66` edge `0.181` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.3215` n `33` status `ready` deltaP `15.6882` edge `0.1276` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

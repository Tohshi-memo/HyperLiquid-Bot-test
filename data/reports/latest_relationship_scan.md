# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T03:37:27.114961+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4285`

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

- `market_context_high->unknown_4h` score `968.1575` n `51` status `ready` deltaP `3.6585` edge `80.6554` maxDD `0.0`
- `market_context_high->unknown_1h` score `231.653` n `51` status `ready` deltaP `3.7131` edge `19.2883` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.3212` n `51` status `ready` deltaP `69.9653` edge `5.227` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.6167` n `51` status `ready` deltaP `65.1042` edge `4.4507` maxDD `0.0`
- `market_context_high->equity_24h` score `28.3234` n `51` status `ready` deltaP `38.3681` edge `2.1045` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.2069` n `51` status `ready` deltaP `49.7998` edge `1.7439` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.8788` n `51` status `ready` deltaP `43.8337` edge `1.3388` maxDD `-3.2901`
- `market_context_high->equity_4h` score `8.0951` n `51` status `ready` deltaP `36.2327` edge `0.4609` maxDD `-1.229`
- `market_context_high->index_24h` score `6.3436` n `51` status `ready` deltaP `41.8403` edge `0.2497` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.0312` n `51` status `ready` deltaP `39.4914` edge `0.6023` maxDD `-3.3879`
- `news_risk_high->crypto_alt_4h` score `4.6141` n `46` status `ready` deltaP `25.5898` edge `0.656` maxDD `-14.8033`
- `news_risk_high->crypto_major_4h` score `3.4005` n `46` status `ready` deltaP `16.1254` edge `0.599` maxDD `-17.6435`
- `news_risk_high->crypto_major_1h` score `3.1776` n `58` status `ready` deltaP `13.5608` edge `0.3028` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7643` n `46` status `ready` deltaP `33.4438` edge `0.0257` maxDD `-0.1304`
- `market_context_high->index_4h` score `2.1771` n `51` status `ready` deltaP `22.0499` edge `0.0621` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8007` n `51` status `ready` deltaP `9.8421` edge `0.2856` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.3935` n `51` status `ready` deltaP `6.9831` edge `0.2286` maxDD `-5.387`
- `news_risk_high->crypto_alt_1h` score `0.747` n `58` status `ready` deltaP `2.3178` edge `0.1933` maxDD `-6.039`
- `news_risk_high->commodity_4h` score `0.7015` n `46` status `ready` deltaP `19.9033` edge `0.0158` maxDD `-0.6844`
- `news_risk_high->commodity_1h` score `0.3904` n `58` status `ready` deltaP `7.867` edge `0.007` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

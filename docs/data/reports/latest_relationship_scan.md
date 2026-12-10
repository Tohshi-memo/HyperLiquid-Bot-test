# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T03:52:26.125979+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9460`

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

- `news_risk_high->crypto_major_24h` score `83.0543` n `49` status `ready` deltaP `47.8707` edge `6.7137` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `71.3161` n `49` status `ready` deltaP `43.5764` edge `5.6525` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.3769` n `31` status `ready` deltaP `51.9817` edge `1.5182` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.4818` n `49` status `ready` deltaP `45.6137` edge `1.3366` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.2116` n `49` status `ready` deltaP `31.5735` edge `1.0273` maxDD `-3.2794`
- `news_risk_high->unknown_24h` score `11.6423` n `49` status `ready` deltaP `3.2986` edge `0.9482` maxDD `0.0`
- `news_risk_high->crypto_alt_4h` score `10.8357` n `49` status `ready` deltaP `29.7442` edge `0.7843` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.2684` n `31` status `ready` deltaP `30.7976` edge `0.7011` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.3086` n `49` status `ready` deltaP `41.3513` edge `0.3823` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.1088` n `49` status `ready` deltaP `51.7325` edge `0.1784` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.9001` n `49` status `ready` deltaP `51.2578` edge `0.1542` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.2147` n `31` status `ready` deltaP `17.8095` edge `0.3445` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.348` n `49` status `ready` deltaP `45.9277` edge `0.0751` maxDD `-0.183`
- `news_risk_high->crypto_major_1h` score `2.6637` n `49` status `ready` deltaP `10.4363` edge `0.2808` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3993` n `49` status `ready` deltaP `30.5314` edge `0.0145` maxDD `-0.1146`
- `market_context_high->equity_4h` score `1.7555` n `31` status `ready` deltaP `16.3454` edge `0.0897` maxDD `-1.8569`
- `market_context_high->fx_4h` score `1.7182` n `31` status `ready` deltaP `22.2365` edge `0.0261` maxDD `-0.1598`
- `market_context_high->index_4h` score `1.7057` n `31` status `ready` deltaP `20.6382` edge `0.0228` maxDD `-0.1266`
- `news_risk_high->crypto_alt_1h` score `1.6276` n `49` status `ready` deltaP `6.9534` edge `0.1856` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.5503` n `49` status `ready` deltaP `22.6139` edge `0.0134` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

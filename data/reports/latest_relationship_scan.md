# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T21:52:36.624340+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10738`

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

- `market_context_high->unknown_24h` score `836.115` n `31` status `ready` deltaP `3.2929` edge `69.6543` maxDD `0.0`
- `news_risk_high->unknown_24h` score `158.8254` n `49` status `ready` deltaP `3.2929` edge `13.2135` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `79.9666` n `49` status `ready` deltaP `45.0041` edge `6.4755` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `66.7899` n `49` status `ready` deltaP `37.6083` edge `5.3151` maxDD `0.0`
- `market_context_high->unknown_4h` score `30.64` n `31` status `ready` deltaP `2.8718` edge `2.5447` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.8495` n `31` status `ready` deltaP `45.7539` edge `2.0991` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `28.0883` n `31` status `ready` deltaP `34.3825` edge `2.1185` maxDD `-0.2287`
- `news_risk_high->unknown_1h` score `25.6592` n `49` status `ready` deltaP `2.166` edge `2.1392` maxDD `-0.5632`
- `market_context_high->crypto_major_4h` score `22.8049` n `31` status `ready` deltaP `54.4207` edge `1.5376` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `17.9825` n `31` status `ready` deltaP `15.6426` edge `1.6409` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.6108` n `49` status `ready` deltaP `39.6315` edge `1.0539` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.6395` n `49` status `ready` deltaP `34.0125` edge `1.0467` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.9424` n `49` status `ready` deltaP `30.6589` edge `0.7871` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.3751` n `31` status `ready` deltaP `31.7123` edge `0.7039` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `5.9175` n `49` status `ready` deltaP `35.1678` edge `0.3076` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `5.7222` n `49` status `ready` deltaP `50.8188` edge `0.1423` maxDD `-0.0059`
- `news_risk_high->index_24h` score `5.1852` n `49` status `ready` deltaP `44.523` edge `0.1495` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `5.0733` n `31` status `ready` deltaP `16.7616` edge `0.3397` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.019` n `49` status `ready` deltaP `43.946` edge `0.0609` maxDD `-0.183`
- `market_context_high->equity_4h` score `3.368` n `31` status `ready` deltaP `18.9368` edge `0.2068` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

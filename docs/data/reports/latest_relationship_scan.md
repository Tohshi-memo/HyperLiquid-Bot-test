# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T03:37:32.798964+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5381`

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

- `news_risk_high->unknown_4h` score `934.1676` n `39` status `ready` deltaP `7.2467` edge `77.8062` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `528.9173` n `36` status `ready` deltaP `6.0659` edge `44.036` maxDD `0.0`
- `market_context_high->unknown_1h` score `257.2753` n `37` status `ready` deltaP `6.3886` edge `21.4162` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `231.1538` n `39` status `ready` deltaP `-1.6264` edge `19.2834` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `51.1719` n `39` status `ready` deltaP `9.7843` edge `4.2162` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `6.9601` n `36` status `ready` deltaP `16.9362` edge `0.5331` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `4.5637` n `36` status `ready` deltaP `15.8771` edge `0.3826` maxDD `-6.9842`
- `market_context_high->metal_24h` score `2.5625` n `36` status `ready` deltaP `22.304` edge `0.1067` maxDD `-1.6814`
- `market_context_high->crypto_alt_1h` score `2.5173` n `37` status `ready` deltaP `27.3224` edge `0.0487` maxDD `-0.6858`
- `market_context_high->commodity_24h` score `2.3972` n `36` status `ready` deltaP `20.932` edge `0.0979` maxDD `-1.348`
- `market_context_high->index_24h` score `2.0317` n `36` status `ready` deltaP `23.5413` edge `0.0369` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.3066` n `37` status `ready` deltaP `15.6215` edge `0.0265` maxDD `-0.4077`
- `market_context_high->equity_24h` score `1.2482` n `36` status `ready` deltaP `19.9066` edge `0.0565` maxDD `-5.1486`
- `news_risk_high->metal_4h` score `1.2038` n `39` status `ready` deltaP `18.5937` edge `0.0105` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `0.8198` n `39` status `ready` deltaP `14.8101` edge `0.0042` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.7616` n `37` status `ready` deltaP `5.6485` edge `0.0581` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `0.681` n `39` status `ready` deltaP `20.0773` edge `-0.0203` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2662` n `39` status `ready` deltaP `8.675` edge `0.002` maxDD `-0.056`
- `market_context_high->fx_24h` score `-0.1813` n `36` status `ready` deltaP `9.4598` edge `-0.0174` maxDD `-1.1797`
- `market_context_high->equity_4h` score `-0.1826` n `37` status `ready` deltaP `-10.4565` edge `0.1199` maxDD `-1.2215`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

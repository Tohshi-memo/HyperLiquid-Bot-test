# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T00:22:28.954677+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8413`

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

- `news_risk_high->unknown_4h` score `772.1716` n `46` status `ready` deltaP `8.7222` edge `64.2967` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `222.413` n `39` status `ready` deltaP `-2.1367` edge `18.5584` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.7778` n `46` status `ready` deltaP `9.1122` edge `4.1045` maxDD `-0.7014`
- `news_risk_high->fx_4h` score `1.2527` n `46` status `ready` deltaP `20.102` edge `0.005` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.2125` n `51` status `ready` deltaP `12.4193` edge `0.0422` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `1.2054` n `39` status `ready` deltaP `27.7912` edge `-0.0045` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `0.7064` n `63` status `ready` deltaP `10.4078` edge `0.0146` maxDD `-0.3427`
- `news_risk_high->metal_1h` score `0.6932` n `46` status `ready` deltaP `12.1453` edge `0.0025` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.5074` n `51` status `ready` deltaP `16.7772` edge `0.0001` maxDD `-0.4183`
- `news_risk_high->metal_4h` score `0.2833` n `46` status `ready` deltaP `7.9733` edge `0.0088` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2205` n `46` status `ready` deltaP `10.7569` edge `-0.0103` maxDD `-0.3182`
- `market_context_high->crypto_alt_1h` score `-0.2894` n `63` status `ready` deltaP `8.1314` edge `-0.0178` maxDD `-3.5473`
- `market_context_high->fx_1h` score `-0.3334` n `63` status `ready` deltaP `1.2428` edge `-0.0046` maxDD `-0.3812`
- `market_context_high->index_4h` score `-0.5195` n `51` status `ready` deltaP `0.6337` edge `0.0075` maxDD `-0.2659`
- `news_risk_high->fx_1h` score `-0.6164` n `46` status `ready` deltaP `-6.0726` edge `0.0001` maxDD `-0.0917`
- `market_context_high->equity_4h` score `-0.7328` n `51` status `ready` deltaP `-1.6529` edge `0.0219` maxDD `-2.386`
- `market_context_high->metal_1h` score `-0.8246` n `63` status `ready` deltaP `-3.2792` edge `-0.0062` maxDD `-0.5858`
- `market_context_high->index_1h` score `-1.3978` n `63` status `ready` deltaP `-8.9987` edge `-0.0067` maxDD `-0.3165`
- `market_context_high->equity_1h` score `-1.4879` n `63` status `ready` deltaP `-1.7203` edge `-0.0546` maxDD `-1.967`
- `news_risk_high->index_1h` score `-1.6309` n `46` status `ready` deltaP `-12.1388` edge `-0.0068` maxDD `-0.1878`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

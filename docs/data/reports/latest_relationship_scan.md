# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T08:37:32.134820+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11859`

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

- `news_risk_high->unknown_24h` score `878.941` n `33` status `ready` deltaP `-0.6827` edge `73.2668` maxDD `-0.7064`
- `news_risk_high->unknown_1h` score `16.544` n `63` status `ready` deltaP `-0.2447` edge `1.4079` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `5.0079` n `33` status `ready` deltaP `45.7539` edge `0.1123` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.0419` n `33` status `ready` deltaP `26.8001` edge `0.0211` maxDD `-0.0352`
- `news_risk_high->metal_24h` score `1.3506` n `33` status `ready` deltaP `25.5817` edge `-0.0255` maxDD `-0.2664`
- `news_risk_high->fx_4h` score `1.2412` n `58` status `ready` deltaP `23.6052` edge `0.004` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `1.1829` n `63` status `ready` deltaP `18.254` edge `0.0027` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2847` n `63` status `ready` deltaP `9.3599` edge `-0.0023` maxDD `-0.221`
- `news_risk_high->metal_4h` score `0.0087` n `58` status `ready` deltaP `7.1747` edge `-0.0035` maxDD `-0.4576`
- `market_context_high->metal_24h` score `0.0081` n `139` status `ready` deltaP `7.9449` edge `0.0555` maxDD `-3.6233`
- `news_risk_high->crypto_alt_1h` score `-0.0976` n `63` status `ready` deltaP `4.8665` edge `0.039` maxDD `-2.6997`
- `market_context_high->metal_1h` score `-0.3081` n `139` status `ready` deltaP `5.0091` edge `0.0058` maxDD `-0.9622`
- `news_risk_high->crypto_alt_4h` score `-0.3385` n `58` status `ready` deltaP `10.9799` edge `0.0587` maxDD `-10.0241`
- `market_context_high->index_1h` score `-0.3806` n `139` status `ready` deltaP `3.3828` edge `0.001` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4275` n `139` status `ready` deltaP `10.2303` edge `0.0291` maxDD `-1.5022`
- `market_context_high->commodity_4h` score `-0.5904` n `139` status `ready` deltaP `8.6133` edge `-0.0022` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6101` n `139` status `ready` deltaP `0.3597` edge `-0.0021` maxDD `-0.4246`
- `news_risk_high->crypto_major_1h` score `-0.7099` n `63` status `ready` deltaP `2.4713` edge `-0.0103` maxDD `-5.1079`
- `news_risk_high->commodity_4h` score `-0.7157` n `58` status `ready` deltaP `2.3618` edge `0.0091` maxDD `-1.0925`
- `market_context_high->index_4h` score `-0.7874` n `139` status `ready` deltaP `-0.3526` edge `0.0091` maxDD `-0.9491`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

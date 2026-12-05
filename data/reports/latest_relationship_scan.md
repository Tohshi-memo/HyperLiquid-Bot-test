# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T12:52:31.826687+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3933`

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

- `market_context_high->unknown_4h` score `662.9898` n `63` status `ready` deltaP `2.2237` edge `55.241` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `55.0129` n `63` status `ready` deltaP `60.7391` edge `4.1891` maxDD `-0.4365`
- `market_context_high->crypto_alt_24h` score `44.6984` n `63` status `ready` deltaP `53.6954` edge `3.4327` maxDD `-3.5978`
- `market_context_high->equity_24h` score `22.7423` n `63` status `ready` deltaP `31.4236` edge `1.6857` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.6197` n `63` status `ready` deltaP `50.4743` edge `1.5238` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `15.1528` n `63` status `ready` deltaP `37.05` edge `1.1344` maxDD `-7.1597`
- `market_context_high->commodity_24h` score `8.2231` n `63` status `ready` deltaP `40.501` edge `0.5076` maxDD `-3.3879`
- `market_context_high->equity_4h` score `6.467` n `63` status `ready` deltaP `30.6572` edge `0.3624` maxDD `-1.229`
- `market_context_high->index_24h` score `4.9988` n `63` status `ready` deltaP `31.9444` edge `0.2036` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `2.8872` n `63` status `ready` deltaP `11.3939` edge `0.289` maxDD `-7.2824`
- `market_context_high->index_4h` score `1.5842` n `63` status `ready` deltaP `16.7393` edge `0.0481` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.3905` n `63` status `ready` deltaP `7.7702` edge `0.2262` maxDD `-5.6455`
- `market_context_high->commodity_4h` score `0.6377` n `63` status `ready` deltaP `7.438` edge `0.0798` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.4766` n `63` status `ready` deltaP `13.0715` edge `0.0023` maxDD `-0.2674`
- `market_context_high->index_1h` score `-0.0985` n `63` status `ready` deltaP `4.838` edge `0.0046` maxDD `-0.2714`
- `market_context_high->fx_4h` score `-0.1083` n `63` status `ready` deltaP `10.0659` edge `-0.0056` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `-0.1529` n `63` status `ready` deltaP `5.0756` edge `0.0027` maxDD `-1.1581`
- `market_context_high->equity_1h` score `-0.4804` n `63` status `ready` deltaP `3.0416` edge `0.0236` maxDD `-3.0464`
- `market_context_high->fx_24h` score `-0.7338` n `63` status `ready` deltaP `14.0625` edge `0.0248` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-1.8256` n `63` status `ready` deltaP `-17.0877` edge `-0.0436` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

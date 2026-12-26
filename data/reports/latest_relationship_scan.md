# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T04:52:38.331486+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11918`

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

- `news_risk_high->unknown_1h` score `3.8678` n `58` status `ready` deltaP `0.2736` edge `0.3481` maxDD `-1.2083`
- `news_risk_high->crypto_alt_4h` score `1.3202` n `51` status `ready` deltaP `16.9716` edge `0.1453` maxDD `-4.8012`
- `news_risk_high->fx_1h` score `1.1845` n `58` status `ready` deltaP `18.2893` edge `0.0026` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.8625` n `51` status `ready` deltaP `24.6622` edge `0.0041` maxDD `-0.3012`
- `news_risk_high->crypto_alt_1h` score `0.8073` n `58` status `ready` deltaP `8.9201` edge `0.0598` maxDD `-1.4929`
- `news_risk_high->metal_4h` score `0.4352` n `51` status `ready` deltaP `11.962` edge `-0.0016` maxDD `-0.3506`
- `market_context_high->metal_24h` score `0.2282` n `139` status `ready` deltaP `10.4567` edge `0.0571` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.1326` n `58` status `ready` deltaP `6.5249` edge `-0.0029` maxDD `-0.221`
- `news_risk_high->commodity_4h` score `-0.0713` n `51` status `ready` deltaP `6.794` edge `0.0119` maxDD `-0.9732`
- `market_context_high->metal_1h` score `-0.2847` n `139` status `ready` deltaP `5.4582` edge `0.0058` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4203` n `139` status `ready` deltaP `2.6343` edge `0.0009` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4329` n `139` status `ready` deltaP `10.1569` edge `0.0289` maxDD `-1.5022`
- `market_context_high->fx_1h` score `-0.5263` n `139` status `ready` deltaP `1.4076` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5764` n `139` status `ready` deltaP `8.8535` edge `-0.002` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.8728` n `139` status `ready` deltaP `-1.951` edge `0.0088` maxDD `-0.9491`
- `news_risk_high->crypto_major_1h` score `-0.9363` n `58` status `ready` deltaP `0.3768` edge `-0.0259` maxDD `-5.0651`
- `market_context_high->metal_4h` score `-0.948` n `139` status `ready` deltaP `0.4935` edge `0.0085` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0387` n `139` status `ready` deltaP `-2.4642` edge `-0.0102` maxDD `-2.19`
- `news_risk_high->index_1h` score `-1.2279` n `58` status `ready` deltaP `-10.7991` edge `-0.0028` maxDD `-0.2026`
- `market_context_high->equity_24h` score `-1.3977` n `139` status `ready` deltaP `6.0152` edge `0.3104` maxDD `-23.0422`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

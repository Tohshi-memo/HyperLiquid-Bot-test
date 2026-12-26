# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T08:52:32.513356+00:00`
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

- `news_risk_high->unknown_24h` score `901.9987` n `34` status `ready` deltaP `-0.3262` edge `75.1859` maxDD `-0.7064`
- `news_risk_high->unknown_1h` score `35.1358` n `64` status `ready` deltaP `0.0281` edge `2.9554` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.9887` n `34` status `ready` deltaP `45.7539` edge `0.1107` maxDD `0.0`
- `news_risk_high->fx_24h` score `1.866` n `34` status `ready` deltaP `24.661` edge `0.0207` maxDD `-0.0352`
- `news_risk_high->metal_24h` score `1.3878` n `34` status `ready` deltaP `26.0323` edge `-0.0254` maxDD `-0.2664`
- `news_risk_high->fx_4h` score `1.2412` n `58` status `ready` deltaP `23.6052` edge `0.004` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `1.0964` n `64` status `ready` deltaP `17.1875` edge `0.0026` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.3172` n `64` status `ready` deltaP `9.9551` edge `-0.0021` maxDD `-0.221`
- `news_risk_high->metal_4h` score `0.0087` n `58` status `ready` deltaP `7.1747` edge `-0.0035` maxDD `-0.4576`
- `market_context_high->metal_24h` score `-0.007` n `139` status `ready` deltaP `7.7716` edge `0.0554` maxDD `-3.6233`
- `news_risk_high->crypto_alt_1h` score `-0.2194` n `64` status `ready` deltaP `4.1729` edge `0.0383` maxDD `-2.7521`
- `market_context_high->metal_1h` score `-0.3081` n `139` status `ready` deltaP `5.0091` edge `0.0058` maxDD `-0.9622`
- `news_risk_high->crypto_alt_4h` score `-0.3275` n `58` status `ready` deltaP `11.1321` edge `0.0591` maxDD `-10.0241`
- `market_context_high->index_1h` score `-0.3884` n `139` status `ready` deltaP `3.2331` edge `0.001` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4275` n `139` status `ready` deltaP `10.2303` edge `0.0291` maxDD `-1.5022`
- `market_context_high->commodity_4h` score `-0.5817` n `139` status `ready` deltaP `8.7656` edge `-0.0021` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6101` n `139` status `ready` deltaP `0.3597` edge `-0.0021` maxDD `-0.4246`
- `news_risk_high->commodity_4h` score `-0.7023` n `58` status `ready` deltaP `2.5141` edge `0.0092` maxDD `-1.0925`
- `news_risk_high->crypto_major_1h` score `-0.7444` n `64` status `ready` deltaP `1.7777` edge `-0.0101` maxDD `-5.1079`
- `market_context_high->index_4h` score `-0.7953` n `139` status `ready` deltaP `-0.5048` edge `0.0091` maxDD `-0.9491`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

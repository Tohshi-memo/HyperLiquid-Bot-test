# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T11:52:29.031119+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11768`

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

- `news_risk_high->unknown_24h` score `858.4528` n `35` status `ready` deltaP `5.2042` edge `71.5202` maxDD `-0.7064`
- `news_risk_high->unknown_1h` score `20.1591` n `74` status `ready` deltaP `-2.6056` edge `1.7249` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `5.0019` n `35` status `ready` deltaP `45.7539` edge `0.1118` maxDD `0.0`
- `news_risk_high->metal_24h` score `1.868` n `35` status `ready` deltaP `30.255` edge `-0.0228` maxDD `-0.1921`
- `news_risk_high->fx_24h` score `1.6404` n `35` status `ready` deltaP `21.2577` edge `0.0203` maxDD `-0.0254`
- `news_risk_high->fx_4h` score `0.8586` n `62` status `ready` deltaP `18.8975` edge `0.0035` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.7833` n `74` status `ready` deltaP `13.3638` edge `0.002` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.3974` n `74` status `ready` deltaP `11.4218` edge `-0.0016` maxDD `-0.221`
- `news_risk_high->metal_4h` score `0.2594` n `62` status `ready` deltaP `11.7722` edge `-0.002` maxDD `-0.4576`
- `market_context_high->metal_24h` score `-0.1926` n `139` status `ready` deltaP `5.6918` edge `0.0538` maxDD `-3.6233`
- `news_risk_high->crypto_alt_1h` score `-0.3421` n `74` status `ready` deltaP `3.7506` edge `0.0297` maxDD `-3.8849`
- `market_context_high->metal_1h` score `-0.3556` n `139` status `ready` deltaP `4.1109` edge `0.0057` maxDD `-0.9622`
- `news_risk_high->index_1h` score `-0.3838` n `74` status `ready` deltaP `-3.0102` edge `-0.0017` maxDD `-0.1951`
- `market_context_high->index_24h` score `-0.4298` n `139` status `ready` deltaP `10.2303` edge `0.0288` maxDD `-1.5022`
- `market_context_high->index_1h` score `-0.4515` n `139` status `ready` deltaP `2.0355` edge `0.0009` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5313` n `139` status `ready` deltaP `9.6157` edge `-0.0013` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6221` n `139` status `ready` deltaP `0.21` edge `-0.0021` maxDD `-0.4246`
- `news_risk_high->crypto_major_1h` score `-0.7274` n `74` status `ready` deltaP `1.9583` edge `-0.0071` maxDD `-5.2699`
- `news_risk_high->commodity_4h` score `-0.7766` n `62` status `ready` deltaP `-2.7537` edge `0.0059` maxDD `-1.3023`
- `market_context_high->index_4h` score `-0.8404` n `139` status `ready` deltaP `-1.3413` edge `0.0089` maxDD `-0.9491`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

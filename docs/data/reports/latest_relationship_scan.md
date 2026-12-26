# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T11:37:35.376077+00:00`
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

- `news_risk_high->unknown_24h` score `828.0723` n `36` status `ready` deltaP `2.7586` edge `69.0048` maxDD `-0.7064`
- `news_risk_high->unknown_1h` score `20.4712` n `74` status `ready` deltaP `-1.4039` edge `1.7429` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.9911` n `36` status `ready` deltaP `45.7539` edge `0.1109` maxDD `0.0`
- `news_risk_high->metal_24h` score `1.6168` n `36` status `ready` deltaP `28.0473` edge `-0.0244` maxDD `-0.2276`
- `news_risk_high->fx_24h` score `1.4959` n `36` status `ready` deltaP `19.5263` edge `0.0198` maxDD `-0.0254`
- `news_risk_high->fx_4h` score `0.9779` n `62` status `ready` deltaP `20.3579` edge `0.0037` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.7833` n `74` status `ready` deltaP `13.3638` edge `0.002` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.3974` n `74` status `ready` deltaP `11.4218` edge `-0.0016` maxDD `-0.221`
- `news_risk_high->metal_4h` score `0.1812` n `62` status `ready` deltaP `10.3117` edge `-0.0023` maxDD `-0.4576`
- `market_context_high->metal_24h` score `-0.1775` n `139` status `ready` deltaP `5.8651` edge `0.0539` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3556` n `139` status `ready` deltaP `4.1109` edge `0.0057` maxDD `-0.9622`
- `news_risk_high->index_1h` score `-0.3843` n `74` status `ready` deltaP `-3.0102` edge `-0.0017` maxDD `-0.1999`
- `news_risk_high->crypto_alt_1h` score `-0.4155` n `74` status `ready` deltaP `2.549` edge `0.0283` maxDD `-3.8849`
- `market_context_high->index_24h` score `-0.4298` n `139` status `ready` deltaP `10.2303` edge `0.0288` maxDD `-1.5022`
- `market_context_high->index_1h` score `-0.4515` n `139` status `ready` deltaP `2.0355` edge `0.0009` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.54` n `139` status `ready` deltaP `9.4632` edge `-0.0014` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6221` n `139` status `ready` deltaP `0.21` edge `-0.0021` maxDD `-0.4246`
- `news_risk_high->commodity_4h` score `-0.691` n `62` status `ready` deltaP `-1.2933` edge `0.0067` maxDD `-1.2665`
- `news_risk_high->crypto_major_1h` score `-0.7071` n `74` status `ready` deltaP `1.9583` edge `-0.0045` maxDD `-5.2699`
- `market_context_high->index_4h` score `-0.8324` n `139` status `ready` deltaP `-1.1888` edge `0.0089` maxDD `-0.9491`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

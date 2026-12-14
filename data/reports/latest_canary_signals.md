# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T19:22:42.371155+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0578` n `13`; crypto_alt avg `0.161` n `240`; crypto_major avg `0.2741` n `8`; equity avg `-0.0309` n `169`; fx avg `0.0016` n `6`; index avg `-0.0032` n `27`; metal avg `0.0085` n `21`; unknown avg `0.2847` n `1277`
- 1h: commodity avg `0.0237` n `13`; crypto_alt avg `0.1979` n `240`; crypto_major avg `0.4405` n `8`; equity avg `0.288` n `169`; fx avg `0.0113` n `6`; index avg `0.0243` n `27`; metal avg `-0.0238` n `21`; unknown avg `0.1755` n `1257`
- 4h: commodity avg `-0.0721` n `13`; crypto_alt avg `-1.1102` n `240`; crypto_major avg `-0.7955` n `8`; equity avg `-1.735` n `169`; fx avg `-0.0245` n `6`; index avg `-0.1873` n `27`; metal avg `-0.2759` n `21`; unknown avg `5.3267` n `1245`
- 24h: commodity avg `0.0198` n `13`; crypto_alt avg `-1.2633` n `240`; crypto_major avg `-1.0998` n `8`; equity avg `-1.2202` n `169`; fx avg `-0.1176` n `6`; index avg `-0.1045` n `27`; metal avg `-0.8962` n `21`; unknown avg `-0.754` n `1013`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1731`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1194`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1153`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1123`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1116`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.098`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T07:22:35.459485+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0029` n `13`; crypto_alt avg `0.0628` n `240`; crypto_major avg `0.1891` n `8`; equity avg `0.0269` n `169`; fx avg `0.0034` n `6`; index avg `-0.003` n `27`; metal avg `0.0084` n `21`; unknown avg `0.0276` n `1269`
- 1h: commodity avg `-0.0062` n `13`; crypto_alt avg `0.526` n `240`; crypto_major avg `0.0706` n `8`; equity avg `0.0807` n `169`; fx avg `0.0104` n `6`; index avg `0.0055` n `27`; metal avg `-0.0017` n `21`; unknown avg `-0.3454` n `1253`
- 4h: commodity avg `-0.006` n `13`; crypto_alt avg `-0.7166` n `240`; crypto_major avg `-0.9981` n `8`; equity avg `-0.175` n `169`; fx avg `0.004` n `6`; index avg `-0.0235` n `27`; metal avg `-0.0048` n `21`; unknown avg `10.8579` n `1219`
- 24h: commodity avg `0.0492` n `13`; crypto_alt avg `-0.4764` n `240`; crypto_major avg `-1.1564` n `8`; equity avg `-0.2279` n `169`; fx avg `0.0519` n `6`; index avg `-0.0968` n `27`; metal avg `-0.0191` n `21`; unknown avg `254.3114` n `1039`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1356`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1102`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1069`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1024`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1022`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal

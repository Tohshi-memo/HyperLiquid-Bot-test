# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T19:22:36.753560+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1153` n `13`; crypto_alt avg `-0.2487` n `240`; crypto_major avg `-0.3402` n `8`; equity avg `-0.2725` n `169`; fx avg `-0.0029` n `6`; index avg `-0.0233` n `27`; metal avg `-0.0765` n `21`; unknown avg `0.4097` n `1275`
- 1h: commodity avg `-0.2126` n `13`; crypto_alt avg `-0.3256` n `240`; crypto_major avg `-0.1888` n `8`; equity avg `-0.37` n `169`; fx avg `0.0104` n `6`; index avg `-0.0372` n `27`; metal avg `-0.0112` n `21`; unknown avg `0.7942` n `1263`
- 4h: commodity avg `0.0056` n `13`; crypto_alt avg `0.6513` n `240`; crypto_major avg `0.6651` n `8`; equity avg `0.3082` n `169`; fx avg `-0.0215` n `6`; index avg `0.0878` n `27`; metal avg `0.256` n `21`; unknown avg `3.3114` n `1249`
- 24h: commodity avg `-1.4372` n `13`; crypto_alt avg `-0.7287` n `240`; crypto_major avg `-2.2395` n `8`; equity avg `0.0319` n `169`; fx avg `-0.0775` n `6`; index avg `0.044` n `27`; metal avg `-0.0115` n `21`; unknown avg `167.3319` n `1000`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1805`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1174`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1078`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1051`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.102`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal

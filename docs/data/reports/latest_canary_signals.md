# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T01:37:27.605518+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0006` n `13`; crypto_alt avg `-0.0596` n `240`; crypto_major avg `0.0964` n `8`; equity avg `0.1087` n `169`; fx avg `-0.0039` n `6`; index avg `0.0129` n `27`; metal avg `0.0192` n `21`; unknown avg `1.1752` n `1275`
- 1h: commodity avg `-0.0007` n `13`; crypto_alt avg `-0.2083` n `240`; crypto_major avg `0.1793` n `8`; equity avg `0.2056` n `169`; fx avg `-0.0059` n `6`; index avg `0.0193` n `27`; metal avg `0.025` n `21`; unknown avg `0.9744` n `1261`
- 4h: commodity avg `-0.0286` n `13`; crypto_alt avg `0.0627` n `240`; crypto_major avg `0.8992` n `8`; equity avg `0.2038` n `169`; fx avg `-0.0281` n `6`; index avg `0.0079` n `27`; metal avg `0.0026` n `21`; unknown avg `2.2164` n `1235`
- 24h: commodity avg `-1.298` n `13`; crypto_alt avg `0.2489` n `240`; crypto_major avg `-0.071` n `8`; equity avg `2.0863` n `169`; fx avg `-0.1275` n `6`; index avg `0.2283` n `27`; metal avg `0.5196` n `21`; unknown avg `207.9855` n `956`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1729`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.114`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1096`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0931`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal

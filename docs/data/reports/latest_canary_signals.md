# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T12:07:28.381600+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1928` n `13`; crypto_alt avg `0.0387` n `240`; crypto_major avg `0.0914` n `8`; equity avg `-0.1882` n `169`; fx avg `-0.0116` n `6`; index avg `-0.0233` n `27`; metal avg `-0.0777` n `21`; unknown avg `1.1532` n `1245`
- 1h: commodity avg `-0.1903` n `13`; crypto_alt avg `-0.0079` n `240`; crypto_major avg `0.0522` n `8`; equity avg `0.3641` n `169`; fx avg `-0.0167` n `6`; index avg `0.0416` n `27`; metal avg `0.047` n `21`; unknown avg `1.8209` n `1247`
- 4h: commodity avg `-0.3058` n `13`; crypto_alt avg `1.4659` n `240`; crypto_major avg `0.9364` n `8`; equity avg `2.2955` n `169`; fx avg `0.0161` n `6`; index avg `0.2632` n `27`; metal avg `0.3829` n `21`; unknown avg `3.5414` n `1172`
- 24h: commodity avg `-0.9593` n `13`; crypto_alt avg `-1.6262` n `240`; crypto_major avg `-2.6546` n `8`; equity avg `-2.1452` n `169`; fx avg `-0.1028` n `6`; index avg `-0.3686` n `27`; metal avg `-0.5086` n `21`; unknown avg `0.0281` n `998`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1486`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1371`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.118`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.11`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0988`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0985`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal

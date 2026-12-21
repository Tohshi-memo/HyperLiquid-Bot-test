# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T16:07:34.966503+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0108` n `13`; crypto_alt avg `-0.0214` n `240`; crypto_major avg `-0.0486` n `8`; equity avg `0.0868` n `188`; fx avg `0.0139` n `6`; index avg `-0.0021` n `27`; metal avg `-0.0122` n `21`; unknown avg `0.7533` n `1256`
- 1h: commodity avg `-0.0972` n `13`; crypto_alt avg `-0.345` n `240`; crypto_major avg `0.1418` n `8`; equity avg `0.7665` n `188`; fx avg `-0.0379` n `6`; index avg `0.0631` n `27`; metal avg `0.0485` n `21`; unknown avg `1.6994` n `1262`
- 4h: commodity avg `0.1874` n `13`; crypto_alt avg `-0.6635` n `240`; crypto_major avg `-0.2214` n `8`; equity avg `-0.7553` n `187`; fx avg `0.039` n `6`; index avg `-0.1049` n `27`; metal avg `-0.1356` n `21`; unknown avg `0.1424` n `1256`
- 24h: commodity avg `0.0989` n `13`; crypto_alt avg `-3.2384` n `240`; crypto_major avg `-2.1158` n `8`; equity avg `0.1579` n `187`; fx avg `-0.0874` n `6`; index avg `0.0114` n `27`; metal avg `-0.1889` n `21`; unknown avg `-0.7223` n `858`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1243`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0713`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0585`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0573`, n `668`, weak_sample_signal

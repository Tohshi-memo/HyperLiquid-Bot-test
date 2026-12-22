# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T01:22:34.192746+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0162` n `13`; crypto_alt avg `0.1461` n `240`; crypto_major avg `0.1277` n `8`; equity avg `0.2175` n `188`; fx avg `-0.0193` n `6`; index avg `0.0199` n `27`; metal avg `-0.0129` n `21`; unknown avg `0.4511` n `1296`
- 1h: commodity avg `-0.0235` n `13`; crypto_alt avg `-0.0899` n `240`; crypto_major avg `-0.2797` n `8`; equity avg `-0.1048` n `188`; fx avg `-0.0203` n `6`; index avg `-0.0253` n `27`; metal avg `-0.1407` n `21`; unknown avg `0.0687` n `1278`
- 4h: commodity avg `-0.0034` n `13`; crypto_alt avg `-0.6174` n `240`; crypto_major avg `0.0041` n `8`; equity avg `-0.2446` n `188`; fx avg `-0.0011` n `6`; index avg `-0.0502` n `27`; metal avg `-0.097` n `21`; unknown avg `255.8554` n `1232`
- 24h: commodity avg `0.3797` n `13`; crypto_alt avg `-2.3782` n `240`; crypto_major avg `-1.7914` n `8`; equity avg `0.399` n `187`; fx avg `-0.104` n `6`; index avg `0.0477` n `27`; metal avg `-0.5719` n `21`; unknown avg `0.287` n `818`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1234`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0924`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0783`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0752`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0643`, n `668`, weak_sample_signal

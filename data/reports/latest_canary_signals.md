# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T00:22:25.949166+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0223` n `13`; crypto_alt avg `-0.2121` n `240`; crypto_major avg `0.0419` n `8`; equity avg `-0.0122` n `169`; fx avg `0.0052` n `6`; index avg `-0.0088` n `27`; metal avg `0.0024` n `21`; unknown avg `-0.0532` n `1267`
- 1h: commodity avg `-0.0003` n `13`; crypto_alt avg `0.1143` n `240`; crypto_major avg `0.4018` n `8`; equity avg `-0.232` n `169`; fx avg `0.0254` n `6`; index avg `-0.0265` n `27`; metal avg `-0.0052` n `21`; unknown avg `0.6226` n `1251`
- 4h: commodity avg `-0.0539` n `13`; crypto_alt avg `0.8321` n `240`; crypto_major avg `1.4361` n `8`; equity avg `0.3765` n `169`; fx avg `-0.0242` n `6`; index avg `0.021` n `27`; metal avg `0.0884` n `21`; unknown avg `0.7453` n `1167`
- 24h: commodity avg `-1.1463` n `13`; crypto_alt avg `1.0491` n `240`; crypto_major avg `0.5101` n `8`; equity avg `1.9668` n `169`; fx avg `-0.0799` n `6`; index avg `0.2039` n `27`; metal avg `0.5229` n `21`; unknown avg `192.0913` n `956`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1751`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1172`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1147`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1142`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1112`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1018`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal

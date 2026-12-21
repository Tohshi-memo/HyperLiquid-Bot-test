# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T17:52:35.601473+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0366` n `13`; crypto_alt avg `0.1327` n `240`; crypto_major avg `-0.0622` n `8`; equity avg `-0.0189` n `188`; fx avg `-0.0103` n `6`; index avg `0.0069` n `27`; metal avg `0.0071` n `21`; unknown avg `0.3516` n `1290`
- 1h: commodity avg `-0.0093` n `13`; crypto_alt avg `-0.301` n `240`; crypto_major avg `-0.5322` n `8`; equity avg `0.235` n `188`; fx avg `-0.0221` n `6`; index avg `0.0239` n `27`; metal avg `-0.0227` n `21`; unknown avg `2.5431` n `1272`
- 4h: commodity avg `0.0094` n `13`; crypto_alt avg `-0.5713` n `240`; crypto_major avg `-0.1327` n `8`; equity avg `-0.2909` n `187`; fx avg `-0.0419` n `6`; index avg `-0.0048` n `27`; metal avg `-0.0016` n `21`; unknown avg `-0.5638` n `1258`
- 24h: commodity avg `0.1567` n `13`; crypto_alt avg `-3.7284` n `240`; crypto_major avg `-3.1809` n `8`; equity avg `0.0715` n `187`; fx avg `-0.1325` n `6`; index avg `-0.0169` n `27`; metal avg `-0.2192` n `21`; unknown avg `-0.6133` n `858`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.13`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0933`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0763`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0697`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0678`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0661`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0592`, n `668`, weak_sample_signal

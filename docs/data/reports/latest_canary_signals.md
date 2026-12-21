# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T04:37:47.363768+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0128` n `13`; crypto_alt avg `0.0632` n `240`; crypto_major avg `0.0723` n `8`; equity avg `-0.0113` n `170`; fx avg `-0.0136` n `6`; index avg `-0.0055` n `27`; metal avg `0.0705` n `21`; unknown avg `-0.3651` n `1283`
- 1h: commodity avg `0.0609` n `13`; crypto_alt avg `0.1899` n `240`; crypto_major avg `0.0758` n `8`; equity avg `0.1007` n `170`; fx avg `-0.0479` n `6`; index avg `0.0076` n `27`; metal avg `0.0858` n `21`; unknown avg `-0.2104` n `1259`
- 4h: commodity avg `0.1479` n `13`; crypto_alt avg `0.0105` n `240`; crypto_major avg `-0.5884` n `8`; equity avg `0.8617` n `170`; fx avg `-0.0724` n `6`; index avg `0.0628` n `27`; metal avg `-0.2024` n `21`; unknown avg `1.8359` n `1241`
- 24h: commodity avg `0.095` n `13`; crypto_alt avg `-1.7045` n `240`; crypto_major avg `-1.0896` n `8`; equity avg `0.6766` n `170`; fx avg `-0.1182` n `6`; index avg `0.0544` n `27`; metal avg `0.1605` n `21`; unknown avg `1.1715` n `980`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0824`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0707`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0674`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0627`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0617`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0602`, n `668`, weak_sample_signal

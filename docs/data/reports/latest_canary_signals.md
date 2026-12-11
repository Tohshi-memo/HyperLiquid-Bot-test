# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T16:37:31.532826+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.095` n `13`; crypto_alt avg `-0.2734` n `240`; crypto_major avg `-0.4203` n `8`; equity avg `0.2499` n `169`; fx avg `0.0053` n `6`; index avg `0.0151` n `27`; metal avg `0.0064` n `21`; unknown avg `0.0804` n `1273`
- 1h: commodity avg `0.145` n `13`; crypto_alt avg `0.3031` n `240`; crypto_major avg `0.3635` n `8`; equity avg `0.9011` n `169`; fx avg `-0.0178` n `6`; index avg `0.108` n `27`; metal avg `0.1519` n `21`; unknown avg `2.8583` n `1247`
- 4h: commodity avg `-0.1619` n `13`; crypto_alt avg `-0.3962` n `240`; crypto_major avg `-0.7697` n `8`; equity avg `0.5906` n `169`; fx avg `-0.064` n `6`; index avg `0.1479` n `27`; metal avg `-0.1766` n `21`; unknown avg `5.8847` n `1245`
- 24h: commodity avg `-1.1734` n `13`; crypto_alt avg `-1.2862` n `240`; crypto_major avg `-2.8281` n `8`; equity avg `-0.3732` n `169`; fx avg `-0.1043` n `6`; index avg `-0.0499` n `27`; metal avg `-0.283` n `21`; unknown avg `5.8286` n `1000`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1897`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1261`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1179`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1177`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.11`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1038`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0863`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal

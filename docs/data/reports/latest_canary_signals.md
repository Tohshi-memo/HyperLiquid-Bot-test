# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T19:07:29.041538+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0124` n `13`; crypto_alt avg `-0.015` n `240`; crypto_major avg `0.0245` n `8`; equity avg `-0.2651` n `169`; fx avg `0.0057` n `6`; index avg `-0.0285` n `27`; metal avg `0.0087` n `21`; unknown avg `3.28` n `1259`
- 1h: commodity avg `-0.0479` n `13`; crypto_alt avg `-0.43` n `240`; crypto_major avg `-0.1465` n `8`; equity avg `-0.2072` n `169`; fx avg `0.0122` n `6`; index avg `-0.0209` n `27`; metal avg `0.051` n `21`; unknown avg `0.9371` n `1257`
- 4h: commodity avg `0.2916` n `13`; crypto_alt avg `1.4748` n `240`; crypto_major avg `1.5811` n `8`; equity avg `1.2031` n `169`; fx avg `-0.0192` n `6`; index avg `0.1581` n `27`; metal avg `0.3694` n `21`; unknown avg `4.1726` n `1245`
- 24h: commodity avg `-1.3654` n `13`; crypto_alt avg `-0.4687` n `240`; crypto_major avg `-1.9626` n `8`; equity avg `0.2722` n `169`; fx avg `-0.0802` n `6`; index avg `0.0592` n `27`; metal avg `0.0393` n `21`; unknown avg `6.7062` n `996`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1801`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.12`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1165`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1099`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1081`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1055`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0988`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0933`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal

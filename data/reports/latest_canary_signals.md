# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T06:07:27.542141+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.01` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0943` n `13`; crypto_alt avg `0.1041` n `240`; crypto_major avg `0.1529` n `8`; equity avg `-0.0644` n `212`; fx avg `-0.001` n `6`; index avg `-0.0298` n `27`; metal avg `0.0021` n `21`; unknown avg `1.3255` n `1457`
- 1h: commodity avg `0.3377` n `13`; crypto_alt avg `-0.1158` n `240`; crypto_major avg `-0.1582` n `8`; equity avg `-0.1794` n `212`; fx avg `0.0021` n `6`; index avg `-0.0524` n `27`; metal avg `-0.0208` n `21`; unknown avg `1.1728` n `1453`
- 4h: commodity avg `0.3637` n `13`; crypto_alt avg `-0.954` n `240`; crypto_major avg `-0.7908` n `8`; equity avg `-0.6289` n `212`; fx avg `0.0061` n `6`; index avg `-0.0601` n `27`; metal avg `-0.0284` n `21`; unknown avg `3.6736` n `1427`
- 24h: commodity avg `1.6999` n `13`; crypto_alt avg `-3.5893` n `240`; crypto_major avg `-3.3897` n `8`; equity avg `-1.7647` n `212`; fx avg `-0.0256` n `6`; index avg `-0.2563` n `27`; metal avg `-0.2081` n `21`; unknown avg `1.8672` n `1111`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2301`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1546`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1459`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1414`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.136`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1323`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1258`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1256`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1214`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1211`, n `668`, weak_sample_signal

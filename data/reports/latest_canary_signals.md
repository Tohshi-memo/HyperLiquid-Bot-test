# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T13:07:34.497662+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0016` n `13`; crypto_alt avg `-0.0219` n `240`; crypto_major avg `0.0916` n `8`; equity avg `0.0107` n `170`; fx avg `0.0033` n `6`; index avg `-0.0025` n `27`; metal avg `0.0018` n `21`; unknown avg `0.244` n `1271`
- 1h: commodity avg `0.008` n `13`; crypto_alt avg `-0.1487` n `240`; crypto_major avg `0.0193` n `8`; equity avg `0.0156` n `170`; fx avg `0.003` n `6`; index avg `-0.0009` n `27`; metal avg `-0.0012` n `21`; unknown avg `0.5013` n `1271`
- 4h: commodity avg `0.0069` n `13`; crypto_alt avg `-0.6174` n `240`; crypto_major avg `0.2006` n `8`; equity avg `-0.1621` n `170`; fx avg `0.0041` n `6`; index avg `-0.0157` n `27`; metal avg `0.005` n `21`; unknown avg `0.3569` n `1263`
- 24h: commodity avg `0.0403` n `13`; crypto_alt avg `-1.4686` n `240`; crypto_major avg `-0.5289` n `8`; equity avg `-0.5369` n `170`; fx avg `0.0032` n `6`; index avg `-0.0412` n `27`; metal avg `-0.0412` n `21`; unknown avg `-0.2191` n `988`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1203`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0769`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0616`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.057`, n `668`, weak_sample_signal

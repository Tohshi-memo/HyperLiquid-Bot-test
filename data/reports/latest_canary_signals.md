# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T15:22:54.557673+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0043` n `13`; crypto_alt avg `-0.1411` n `240`; crypto_major avg `-0.0013` n `8`; equity avg `-0.0517` n `170`; fx avg `-0.0027` n `6`; index avg `-0.002` n `27`; metal avg `-0.0075` n `21`; unknown avg `0.0856` n `1289`
- 1h: commodity avg `-0.0087` n `13`; crypto_alt avg `-0.7803` n `240`; crypto_major avg `-0.69` n `8`; equity avg `-0.2139` n `170`; fx avg `0.0133` n `6`; index avg `-0.015` n `27`; metal avg `-0.0247` n `21`; unknown avg `0.1402` n `1269`
- 4h: commodity avg `0.0389` n `13`; crypto_alt avg `-0.4225` n `240`; crypto_major avg `-0.6484` n `8`; equity avg `-0.1911` n `170`; fx avg `0.0163` n `6`; index avg `-0.0123` n `27`; metal avg `-0.0077` n `21`; unknown avg `0.617` n `1259`
- 24h: commodity avg `0.0454` n `13`; crypto_alt avg `-1.4745` n `240`; crypto_major avg `-1.4356` n `8`; equity avg `-0.7357` n `170`; fx avg `0.0083` n `6`; index avg `-0.0495` n `27`; metal avg `-0.0377` n `21`; unknown avg `0.497` n `988`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.115`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0763`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0651`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal

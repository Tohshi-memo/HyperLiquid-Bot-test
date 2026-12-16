# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T18:52:48.575187+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.049` n `13`; crypto_alt avg `0.8786` n `240`; crypto_major avg `0.8803` n `8`; equity avg `0.88` n `170`; fx avg `-0.001` n `6`; index avg `0.0837` n `27`; metal avg `0.1708` n `21`; unknown avg `1.3042` n `1278`
- 1h: commodity avg `-0.0001` n `13`; crypto_alt avg `1.1055` n `240`; crypto_major avg `1.1653` n `8`; equity avg `1.0519` n `170`; fx avg `-0.0051` n `6`; index avg `0.1087` n `27`; metal avg `0.1178` n `21`; unknown avg `1.7613` n `1266`
- 4h: commodity avg `0.2023` n `13`; crypto_alt avg `0.0682` n `240`; crypto_major avg `0.3302` n `8`; equity avg `1.0947` n `170`; fx avg `-0.034` n `6`; index avg `0.1969` n `27`; metal avg `-0.0319` n `21`; unknown avg `4.8602` n `1254`
- 24h: commodity avg `0.964` n `13`; crypto_alt avg `-0.745` n `240`; crypto_major avg `-2.8418` n `8`; equity avg `1.9498` n `170`; fx avg `-0.0548` n `6`; index avg `0.2053` n `27`; metal avg `-0.6172` n `21`; unknown avg `2.3146` n `1147`

## Correlations

- flow_alert_score -> metal_forward_1h_return_pct: corr `0.3314`, n `668`, moderate_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.3173`, n `668`, moderate_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1601`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1539`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1453`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1397`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1294`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1198`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1051`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1006`, n `668`, weak_sample_signal

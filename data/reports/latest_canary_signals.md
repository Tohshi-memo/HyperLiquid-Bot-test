# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T19:07:36.005692+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0267` n `13`; crypto_alt avg `0.2714` n `240`; crypto_major avg `0.3516` n `8`; equity avg `0.1407` n `170`; fx avg `-0.0011` n `6`; index avg `0.0115` n `27`; metal avg `0.0497` n `21`; unknown avg `0.3677` n `1266`
- 1h: commodity avg `0.0489` n `13`; crypto_alt avg `1.2044` n `240`; crypto_major avg `1.6748` n `8`; equity avg `1.3008` n `170`; fx avg `-0.0099` n `6`; index avg `0.1338` n `27`; metal avg `0.2551` n `21`; unknown avg `2.3477` n `1266`
- 4h: commodity avg `0.2361` n `13`; crypto_alt avg `0.4564` n `240`; crypto_major avg `0.9481` n `8`; equity avg `0.6783` n `170`; fx avg `-0.0367` n `6`; index avg `0.1506` n `27`; metal avg `0.0722` n `21`; unknown avg `5.1551` n `1254`
- 24h: commodity avg `0.886` n `13`; crypto_alt avg `-0.6281` n `240`; crypto_major avg `-2.6825` n `8`; equity avg `2.0915` n `170`; fx avg `-0.0541` n `6`; index avg `0.2123` n `27`; metal avg `-0.5326` n `21`; unknown avg `2.2235` n `1147`

## Correlations

- flow_alert_score -> metal_forward_1h_return_pct: corr `0.3574`, n `668`, moderate_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.3383`, n `668`, moderate_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1806`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1732`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1619`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1614`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.156`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1553`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1476`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1472`, n `668`, weak_sample_signal

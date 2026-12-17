# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T22:52:32.399552+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.017` n `13`; crypto_alt avg `0.0607` n `240`; crypto_major avg `0.0589` n `8`; equity avg `0.0102` n `170`; fx avg `-0.0056` n `6`; index avg `-0.0049` n `27`; metal avg `-0.0052` n `21`; unknown avg `0.4867` n `1281`
- 1h: commodity avg `0.0476` n `13`; crypto_alt avg `-0.3503` n `240`; crypto_major avg `-0.5511` n `8`; equity avg `-0.2363` n `170`; fx avg `0.0054` n `6`; index avg `-0.0106` n `27`; metal avg `-0.0494` n `21`; unknown avg `0.9591` n `1255`
- 4h: commodity avg `0.187` n `13`; crypto_alt avg `-0.4463` n `240`; crypto_major avg `-0.9013` n `8`; equity avg `-1.0304` n `170`; fx avg `0.0347` n `6`; index avg `-0.0638` n `27`; metal avg `-0.0954` n `21`; unknown avg `4.5229` n `1217`
- 24h: commodity avg `0.2566` n `13`; crypto_alt avg `5.3043` n `240`; crypto_major avg `4.6536` n `8`; equity avg `3.5827` n `170`; fx avg `-0.1326` n `6`; index avg `0.3725` n `27`; metal avg `0.6431` n `21`; unknown avg `288.0341` n `1112`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1867`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1808`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1787`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.163`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1571`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0994`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0988`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.0948`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T06:37:31.576850+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0331` n `13`; crypto_alt avg `-0.2493` n `240`; crypto_major avg `-0.3298` n `8`; equity avg `-0.1411` n `170`; fx avg `-0.0012` n `6`; index avg `-0.0188` n `27`; metal avg `-0.0519` n `21`; unknown avg `0.7484` n `1277`
- 1h: commodity avg `-0.0301` n `13`; crypto_alt avg `-0.1401` n `240`; crypto_major avg `-0.0574` n `8`; equity avg `-0.1471` n `170`; fx avg `-0.0064` n `6`; index avg `-0.0265` n `27`; metal avg `0.017` n `21`; unknown avg `0.2572` n `1241`
- 4h: commodity avg `-0.0305` n `13`; crypto_alt avg `0.0259` n `240`; crypto_major avg `0.3099` n `8`; equity avg `-0.1997` n `170`; fx avg `-0.0164` n `6`; index avg `-0.0071` n `27`; metal avg `-0.0211` n `21`; unknown avg `0.4193` n `1223`
- 24h: commodity avg `0.0129` n `13`; crypto_alt avg `1.3955` n `240`; crypto_major avg `-0.0913` n `8`; equity avg `1.1345` n `170`; fx avg `-0.0364` n `6`; index avg `0.1701` n `27`; metal avg `-0.057` n `21`; unknown avg `514.5901` n `1094`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1343`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1326`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1281`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.111`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1099`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1097`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1096`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1037`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1023`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal

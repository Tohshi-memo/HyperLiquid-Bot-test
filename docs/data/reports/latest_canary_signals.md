# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T14:37:31.310131+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0227` n `13`; crypto_alt avg `0.2405` n `240`; crypto_major avg `0.3919` n `8`; equity avg `0.882` n `170`; fx avg `-0.012` n `6`; index avg `0.0018` n `27`; metal avg `-0.0076` n `21`; unknown avg `-0.1009` n `1281`
- 1h: commodity avg `0.1174` n `13`; crypto_alt avg `0.2798` n `240`; crypto_major avg `0.5897` n `8`; equity avg `1.1574` n `170`; fx avg `-0.04` n `6`; index avg `0.0346` n `27`; metal avg `0.0088` n `21`; unknown avg `0.065` n `1261`
- 4h: commodity avg `0.2874` n `13`; crypto_alt avg `-0.1124` n `240`; crypto_major avg `0.2486` n `8`; equity avg `0.9179` n `170`; fx avg `-0.0931` n `6`; index avg `0.0171` n `27`; metal avg `0.0077` n `21`; unknown avg `-0.3755` n `1249`
- 24h: commodity avg `0.1131` n `13`; crypto_alt avg `0.1153` n `240`; crypto_major avg `-1.1541` n `8`; equity avg `1.3597` n `170`; fx avg `0.065` n `6`; index avg `0.1751` n `27`; metal avg `-0.335` n `21`; unknown avg `280.3403` n `1110`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.174`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1358`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1267`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.093`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0881`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0809`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0775`, n `668`, weak_sample_signal

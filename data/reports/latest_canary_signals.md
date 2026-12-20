# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T11:37:32.304988+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0092` n `13`; crypto_alt avg `-0.0372` n `240`; crypto_major avg `0.0218` n `8`; equity avg `0.0128` n `170`; fx avg `-0.0003` n `6`; index avg `0.0029` n `27`; metal avg `-0.0009` n `21`; unknown avg `0.6935` n `1289`
- 1h: commodity avg `0.0012` n `13`; crypto_alt avg `-0.1618` n `240`; crypto_major avg `0.102` n `8`; equity avg `0.002` n `170`; fx avg `0.0048` n `6`; index avg `-0.0029` n `27`; metal avg `0.0` n `21`; unknown avg `0.2729` n `1273`
- 4h: commodity avg `0.0237` n `13`; crypto_alt avg `-0.3993` n `240`; crypto_major avg `0.3563` n `8`; equity avg `-0.2184` n `170`; fx avg `0.0061` n `6`; index avg `-0.0134` n `27`; metal avg `0.0104` n `21`; unknown avg `0.4778` n `1230`
- 24h: commodity avg `0.0389` n `13`; crypto_alt avg `-1.2893` n `240`; crypto_major avg `-0.8658` n `8`; equity avg `-0.5245` n `170`; fx avg `-0.0018` n `6`; index avg `-0.0305` n `27`; metal avg `-0.0428` n `21`; unknown avg `-0.2792` n `986`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1189`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0649`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal

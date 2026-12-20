# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T15:07:30.914872+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0091` n `13`; crypto_alt avg `0.2272` n `240`; crypto_major avg `0.3978` n `8`; equity avg `0.0886` n `170`; fx avg `0.0043` n `6`; index avg `-0.0015` n `27`; metal avg `0.0043` n `21`; unknown avg `0.3746` n `1269`
- 1h: commodity avg `-0.0129` n `13`; crypto_alt avg `-0.6722` n `240`; crypto_major avg `-0.6449` n `8`; equity avg `-0.1655` n `170`; fx avg `0.0128` n `6`; index avg `-0.0124` n `27`; metal avg `-0.0138` n `21`; unknown avg `0.9154` n `1271`
- 4h: commodity avg `0.0347` n `13`; crypto_alt avg `-0.1359` n `240`; crypto_major avg `-0.4211` n `8`; equity avg `-0.0912` n `170`; fx avg `0.0206` n `6`; index avg `-0.0111` n `27`; metal avg `0.0015` n `21`; unknown avg `0.8812` n `1261`
- 24h: commodity avg `0.0397` n `13`; crypto_alt avg `-1.2956` n `240`; crypto_major avg `-1.4634` n `8`; equity avg `-0.6874` n `170`; fx avg `0.0104` n `6`; index avg `-0.0491` n `27`; metal avg `-0.0342` n `21`; unknown avg `0.7539` n `984`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0671`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0621`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal

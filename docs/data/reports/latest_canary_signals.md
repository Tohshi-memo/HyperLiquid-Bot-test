# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T07:37:33.199750+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.026` n `13`; crypto_alt avg `0.018` n `240`; crypto_major avg `-0.0987` n `8`; equity avg `-0.1442` n `170`; fx avg `-0.038` n `6`; index avg `-0.0166` n `27`; metal avg `-0.0217` n `21`; unknown avg `1.5144` n `1265`
- 1h: commodity avg `-0.0759` n `13`; crypto_alt avg `0.1902` n `240`; crypto_major avg `0.1584` n `8`; equity avg `0.1301` n `170`; fx avg `0.0098` n `6`; index avg `0.0363` n `27`; metal avg `-0.0368` n `21`; unknown avg `0.4066` n `1247`
- 4h: commodity avg `-0.1263` n `13`; crypto_alt avg `0.074` n `240`; crypto_major avg `0.2869` n `8`; equity avg `-0.1687` n `170`; fx avg `-0.0185` n `6`; index avg `0.0038` n `27`; metal avg `-0.0615` n `21`; unknown avg `0.4027` n `1217`
- 24h: commodity avg `-0.0751` n `13`; crypto_alt avg `1.603` n `240`; crypto_major avg `-0.3367` n `8`; equity avg `1.3663` n `170`; fx avg `-0.0556` n `6`; index avg `0.2362` n `27`; metal avg `-0.1018` n `21`; unknown avg `515.4596` n `1094`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1385`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1338`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1257`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1256`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1222`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1184`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1041`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1039`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0931`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal

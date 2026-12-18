# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T07:52:39.066039+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0158` n `13`; crypto_alt avg `-0.0548` n `240`; crypto_major avg `-0.0508` n `8`; equity avg `0.058` n `170`; fx avg `0.009` n `6`; index avg `0.0001` n `27`; metal avg `-0.0062` n `21`; unknown avg `2.339` n `1273`
- 1h: commodity avg `-0.0764` n `13`; crypto_alt avg `0.0517` n `240`; crypto_major avg `-0.0985` n `8`; equity avg `0.1626` n `170`; fx avg `-0.0205` n `6`; index avg `0.0321` n `27`; metal avg `-0.085` n `21`; unknown avg `5.443` n `1239`
- 4h: commodity avg `-0.0959` n `13`; crypto_alt avg `-0.0985` n `240`; crypto_major avg `-0.0107` n `8`; equity avg `-0.2147` n `170`; fx avg `-0.0074` n `6`; index avg `-0.0112` n `27`; metal avg `-0.0834` n `21`; unknown avg `5.0783` n `1207`
- 24h: commodity avg `-0.0655` n `13`; crypto_alt avg `1.5138` n `240`; crypto_major avg `-0.3709` n `8`; equity avg `1.4646` n `170`; fx avg `-0.0441` n `6`; index avg `0.2241` n `27`; metal avg `-0.082` n `21`; unknown avg `4.4972` n `1086`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1381`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1343`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1234`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1232`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1229`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1193`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1058`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1035`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0937`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal

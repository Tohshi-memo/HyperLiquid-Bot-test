# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T20:07:51.365771+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0405` n `13`; crypto_alt avg `0.1523` n `240`; crypto_major avg `0.0985` n `8`; equity avg `0.3169` n `170`; fx avg `0.0034` n `6`; index avg `0.0229` n `27`; metal avg `0.0652` n `21`; unknown avg `1.0144` n `1254`
- 1h: commodity avg `0.0704` n `13`; crypto_alt avg `-0.1178` n `240`; crypto_major avg `0.1106` n `8`; equity avg `0.442` n `170`; fx avg `0.0038` n `6`; index avg `0.0312` n `27`; metal avg `0.0889` n `21`; unknown avg `0.8665` n `1254`
- 4h: commodity avg `0.2881` n `13`; crypto_alt avg `1.0608` n `240`; crypto_major avg `1.7114` n `8`; equity avg `2.4316` n `170`; fx avg `-0.0249` n `6`; index avg `0.2787` n `27`; metal avg `0.2735` n `21`; unknown avg `4.8883` n `1252`
- 24h: commodity avg `0.8678` n `13`; crypto_alt avg `-1.1608` n `240`; crypto_major avg `-2.824` n `8`; equity avg `2.3416` n `170`; fx avg `-0.0522` n `6`; index avg `0.2037` n `27`; metal avg `-0.4876` n `21`; unknown avg `1.5011` n `1149`

## Correlations

- flow_alert_score -> metal_forward_1h_return_pct: corr `0.2492`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.2309`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.2241`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.2037`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1982`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1736`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1496`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1457`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal

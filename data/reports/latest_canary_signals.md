# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T02:22:33.536959+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.009` n `13`; crypto_alt avg `0.1387` n `240`; crypto_major avg `0.1131` n `8`; equity avg `0.0081` n `169`; fx avg `0.0012` n `6`; index avg `-0.0011` n `27`; metal avg `0.0016` n `21`; unknown avg `0.0616` n `1278`
- 1h: commodity avg `-0.0008` n `13`; crypto_alt avg `0.0131` n `240`; crypto_major avg `0.2361` n `8`; equity avg `0.082` n `169`; fx avg `0.0058` n `6`; index avg `0.0073` n `27`; metal avg `-0.0013` n `21`; unknown avg `-0.2931` n `1262`
- 4h: commodity avg `-0.0094` n `13`; crypto_alt avg `0.3713` n `240`; crypto_major avg `-0.0537` n `8`; equity avg `-0.0183` n `169`; fx avg `0.0093` n `6`; index avg `0.0007` n `27`; metal avg `-0.0189` n `21`; unknown avg `1.6076` n `1238`
- 24h: commodity avg `-0.0164` n `13`; crypto_alt avg `0.349` n `240`; crypto_major avg `0.7019` n `8`; equity avg `0.247` n `169`; fx avg `0.0336` n `6`; index avg `-0.0059` n `27`; metal avg `0.0154` n `21`; unknown avg `109.9041` n `1099`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1582`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1183`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1162`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1081`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1021`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1016`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0883`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal

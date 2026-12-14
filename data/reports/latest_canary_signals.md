# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T03:22:30.381940+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0361` n `13`; crypto_alt avg `-0.257` n `240`; crypto_major avg `-0.2711` n `8`; equity avg `-0.0579` n `169`; fx avg `0.0041` n `6`; index avg `0.0026` n `27`; metal avg `-0.0097` n `21`; unknown avg `-0.1054` n `1279`
- 1h: commodity avg `0.0749` n `13`; crypto_alt avg `-0.1094` n `240`; crypto_major avg `-0.501` n `8`; equity avg `-0.2091` n `169`; fx avg `0.0048` n `6`; index avg `-0.022` n `27`; metal avg `-0.1123` n `21`; unknown avg `0.0671` n `1263`
- 4h: commodity avg `0.1868` n `13`; crypto_alt avg `0.5405` n `240`; crypto_major avg `-0.2046` n `8`; equity avg `-0.4916` n `169`; fx avg `-0.0851` n `6`; index avg `-0.0343` n `27`; metal avg `-0.2479` n `21`; unknown avg `4.7347` n `1237`
- 24h: commodity avg `0.1805` n `13`; crypto_alt avg `0.035` n `240`; crypto_major avg `-0.1266` n `8`; equity avg `-0.5073` n `169`; fx avg `-0.0651` n `6`; index avg `0.0162` n `27`; metal avg `-0.2424` n `21`; unknown avg `0.4048` n `1036`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1552`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.144`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1253`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1147`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1038`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0922`, n `668`, weak_sample_signal

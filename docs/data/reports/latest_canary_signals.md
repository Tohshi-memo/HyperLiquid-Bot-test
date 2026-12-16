# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T08:37:33.116208+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0089` n `13`; crypto_alt avg `-0.1028` n `240`; crypto_major avg `-0.1088` n `8`; equity avg `0.0038` n `169`; fx avg `-0.0161` n `6`; index avg `-0.0034` n `27`; metal avg `-0.0298` n `21`; unknown avg `-0.0182` n `1258`
- 1h: commodity avg `-0.0447` n `13`; crypto_alt avg `-0.001` n `240`; crypto_major avg `0.2264` n `8`; equity avg `-0.0143` n `169`; fx avg `0.0112` n `6`; index avg `-0.0039` n `27`; metal avg `-0.2268` n `21`; unknown avg `0.0643` n `1208`
- 4h: commodity avg `-0.0106` n `13`; crypto_alt avg `-0.7122` n `240`; crypto_major avg `-0.5568` n `8`; equity avg `0.0366` n `169`; fx avg `-0.0155` n `6`; index avg `-0.0272` n `27`; metal avg `-0.2138` n `21`; unknown avg `0.5011` n `1190`
- 24h: commodity avg `0.0212` n `13`; crypto_alt avg `1.6013` n `240`; crypto_major avg `1.6863` n `8`; equity avg `0.2796` n `169`; fx avg `0.0865` n `6`; index avg `-0.0972` n `27`; metal avg `-0.3065` n `21`; unknown avg `45.3968` n `1114`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1713`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1556`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1552`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1302`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1274`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1186`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0911`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal

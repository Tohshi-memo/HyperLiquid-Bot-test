# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T01:37:24.213724+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.691` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.5658` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0022` n `13`; crypto_alt avg `0.0261` n `240`; crypto_major avg `-0.1834` n `8`; equity avg `-0.1542` n `169`; fx avg `0.0145` n `6`; index avg `-0.0103` n `27`; metal avg `-0.0343` n `21`; unknown avg `-0.2129` n `1277`
- 1h: commodity avg `-0.0931` n `13`; crypto_alt avg `-0.1669` n `240`; crypto_major avg `-0.0508` n `8`; equity avg `-0.7586` n `169`; fx avg `0.0656` n `6`; index avg `-0.1071` n `27`; metal avg `-0.0434` n `21`; unknown avg `-0.0455` n `1263`
- 4h: commodity avg `-0.1503` n `13`; crypto_alt avg `-1.8253` n `240`; crypto_major avg `-1.6729` n `8`; equity avg `-0.826` n `169`; fx avg `0.0836` n `6`; index avg `-0.1071` n `27`; metal avg `0.0181` n `21`; unknown avg `-0.0398` n `1241`
- 24h: commodity avg `-0.4123` n `13`; crypto_alt avg `-3.8768` n `240`; crypto_major avg `-3.3917` n `8`; equity avg `-2.3289` n `169`; fx avg `0.0311` n `6`; index avg `-0.2769` n `27`; metal avg `-0.7338` n `21`; unknown avg `203.0336` n `985`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1701`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1447`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1262`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1226`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1195`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1124`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1078`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1064`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0992`, n `668`, weak_sample_signal

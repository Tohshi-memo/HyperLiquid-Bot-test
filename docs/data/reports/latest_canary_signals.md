# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T22:52:31.674251+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0048` n `13`; crypto_alt avg `-0.4444` n `240`; crypto_major avg `-0.5532` n `8`; equity avg `-0.1832` n `196`; fx avg `-0.0025` n `6`; index avg `-0.0155` n `27`; metal avg `-0.0217` n `21`; unknown avg `1.5228` n `1366`
- 1h: commodity avg `0.0278` n `13`; crypto_alt avg `0.2506` n `240`; crypto_major avg `0.1016` n `8`; equity avg `-0.0542` n `196`; fx avg `-0.0079` n `6`; index avg `0.007` n `27`; metal avg `-0.0314` n `21`; unknown avg `0.1211` n `1342`
- 4h: commodity avg `0.127` n `13`; crypto_alt avg `-0.0633` n `240`; crypto_major avg `-0.3001` n `8`; equity avg `0.7466` n `196`; fx avg `0.0018` n `6`; index avg `0.1137` n `27`; metal avg `0.1593` n `21`; unknown avg `0.7584` n `1164`
- 24h: commodity avg `-0.5983` n `13`; crypto_alt avg `-1.4483` n `240`; crypto_major avg `-2.8073` n `8`; equity avg `1.2227` n `196`; fx avg `-0.067` n `6`; index avg `0.1847` n `27`; metal avg `0.2974` n `21`; unknown avg `2.1049` n `1106`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1438`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1004`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0851`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0779`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0754`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal

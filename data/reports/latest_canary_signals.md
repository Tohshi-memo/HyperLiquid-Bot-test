# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T17:22:35.524170+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3016` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0128` n `13`; crypto_alt avg `-0.256` n `240`; crypto_major avg `-0.0645` n `8`; equity avg `-0.1184` n `169`; fx avg `-0.0019` n `6`; index avg `-0.0291` n `27`; metal avg `0.0209` n `21`; unknown avg `-0.1469` n `1280`
- 1h: commodity avg `-0.0377` n `13`; crypto_alt avg `-0.8024` n `240`; crypto_major avg `-0.423` n `8`; equity avg `-0.5556` n `169`; fx avg `0.0225` n `6`; index avg `-0.0902` n `27`; metal avg `-0.0113` n `21`; unknown avg `-0.0795` n `1266`
- 4h: commodity avg `-0.2906` n `13`; crypto_alt avg `-1.3414` n `240`; crypto_major avg `-1.4392` n `8`; equity avg `-0.5235` n `169`; fx avg `0.0378` n `6`; index avg `-0.1376` n `27`; metal avg `0.0293` n `21`; unknown avg `29.9538` n `1252`
- 24h: commodity avg `-0.5392` n `13`; crypto_alt avg `-3.1263` n `240`; crypto_major avg `-2.9251` n `8`; equity avg `-0.5362` n `169`; fx avg `0.2497` n `6`; index avg `-0.1706` n `27`; metal avg `0.4114` n `21`; unknown avg `33.0482` n `1115`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1581`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1444`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1267`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1187`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1183`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.116`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1031`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal

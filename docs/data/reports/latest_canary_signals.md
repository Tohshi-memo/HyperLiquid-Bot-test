# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T16:07:39.442948+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.064` n `13`; crypto_alt avg `-0.1481` n `240`; crypto_major avg `-0.2825` n `8`; equity avg `0.3759` n `169`; fx avg `-0.0119` n `6`; index avg `0.0472` n `27`; metal avg `-0.0462` n `21`; unknown avg `0.5243` n `1254`
- 1h: commodity avg `-0.1661` n `13`; crypto_alt avg `0.1351` n `240`; crypto_major avg `0.0143` n `8`; equity avg `0.6253` n `169`; fx avg `-0.0006` n `6`; index avg `0.0136` n `27`; metal avg `-0.0079` n `21`; unknown avg `66.2722` n `1252`
- 4h: commodity avg `-0.0812` n `13`; crypto_alt avg `-0.3416` n `240`; crypto_major avg `-0.5092` n `8`; equity avg `0.4293` n `169`; fx avg `0.0265` n `6`; index avg `-0.0083` n `27`; metal avg `0.1023` n `21`; unknown avg `66.8408` n `1252`
- 24h: commodity avg `-0.3483` n `13`; crypto_alt avg `-3.4785` n `240`; crypto_major avg `-3.7005` n `8`; equity avg `-1.715` n `169`; fx avg `0.184` n `6`; index avg `-0.2839` n `27`; metal avg `0.1311` n `21`; unknown avg `75.3204` n `1115`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1589`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1512`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1432`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1281`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1224`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1189`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1085`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1048`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal

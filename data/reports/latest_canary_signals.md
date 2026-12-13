# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T07:37:26.627812+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0053` n `13`; crypto_alt avg `0.0596` n `240`; crypto_major avg `0.1479` n `8`; equity avg `0.0883` n `169`; fx avg `0.0005` n `6`; index avg `0.0042` n `27`; metal avg `0.0084` n `21`; unknown avg `-0.4249` n `1276`
- 1h: commodity avg `-0.026` n `13`; crypto_alt avg `-0.1641` n `240`; crypto_major avg `0.0863` n `8`; equity avg `0.056` n `169`; fx avg `-0.0013` n `6`; index avg `0.0019` n `27`; metal avg `-0.0002` n `21`; unknown avg `-0.231` n `1262`
- 4h: commodity avg `-0.0007` n `13`; crypto_alt avg `0.6263` n `240`; crypto_major avg `1.0805` n `8`; equity avg `0.415` n `169`; fx avg `-0.0053` n `6`; index avg `0.0461` n `27`; metal avg `0.0139` n `21`; unknown avg `0.0486` n `1212`
- 24h: commodity avg `0.1293` n `13`; crypto_alt avg `1.1001` n `240`; crypto_major avg `1.7077` n `8`; equity avg `0.7143` n `169`; fx avg `0.0102` n `6`; index avg `0.0416` n `27`; metal avg `0.0279` n `21`; unknown avg `112.0309` n `1087`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1536`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1376`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1116`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.11`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1065`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1048`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1006`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0922`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal

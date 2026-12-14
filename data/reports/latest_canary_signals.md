# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T03:37:25.337095+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0012` n `13`; crypto_alt avg `-0.1219` n `240`; crypto_major avg `-0.1358` n `8`; equity avg `-0.0578` n `169`; fx avg `0.0032` n `6`; index avg `-0.0057` n `27`; metal avg `-0.071` n `21`; unknown avg `0.0025` n `1277`
- 1h: commodity avg `-0.0194` n `13`; crypto_alt avg `-0.5828` n `240`; crypto_major avg `-0.8307` n `8`; equity avg `-0.4644` n `169`; fx avg `0.0007` n `6`; index avg `-0.0417` n `27`; metal avg `-0.1782` n `21`; unknown avg `1.1049` n `1263`
- 4h: commodity avg `0.1476` n `13`; crypto_alt avg `0.4669` n `240`; crypto_major avg `-0.4151` n `8`; equity avg `-0.6474` n `169`; fx avg `-0.0829` n `6`; index avg `-0.0562` n `27`; metal avg `-0.3724` n `21`; unknown avg `2.7464` n `1233`
- 24h: commodity avg `0.1654` n `13`; crypto_alt avg `-0.1741` n `240`; crypto_major avg `-0.4795` n `8`; equity avg `-0.6026` n `169`; fx avg `-0.0605` n `6`; index avg `-0.0003` n `27`; metal avg `-0.3143` n `21`; unknown avg `0.2329` n `1036`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1568`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1437`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1269`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1142`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1018`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0944`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal

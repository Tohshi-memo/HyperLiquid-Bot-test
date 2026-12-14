# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T08:37:40.915265+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0025` n `13`; crypto_alt avg `-0.2329` n `240`; crypto_major avg `-0.5156` n `8`; equity avg `-0.1854` n `169`; fx avg `0.0339` n `6`; index avg `-0.0227` n `27`; metal avg `-0.0214` n `21`; unknown avg `0.1426` n `1207`
- 1h: commodity avg `0.0485` n `13`; crypto_alt avg `-0.6185` n `240`; crypto_major avg `-0.9202` n `8`; equity avg `-0.2202` n `169`; fx avg `0.0334` n `6`; index avg `-0.0248` n `27`; metal avg `-0.2502` n `21`; unknown avg `-0.0755` n `1145`
- 4h: commodity avg `-0.006` n `13`; crypto_alt avg `-0.4063` n `240`; crypto_major avg `-0.4651` n `8`; equity avg `0.1335` n `169`; fx avg `0.0022` n `6`; index avg `0.0099` n `27`; metal avg `-0.2394` n `21`; unknown avg `-0.0321` n `1111`
- 24h: commodity avg `0.2198` n `13`; crypto_alt avg `-0.6548` n `240`; crypto_major avg `-1.5205` n `8`; equity avg `-0.8723` n `169`; fx avg `0.0006` n `6`; index avg `-0.0503` n `27`; metal avg `-0.5814` n `21`; unknown avg `861.3534` n `994`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1627`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1255`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1123`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1068`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1054`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0981`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal

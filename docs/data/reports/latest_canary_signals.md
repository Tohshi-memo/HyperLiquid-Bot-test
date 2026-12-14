# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T15:37:29.869350+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0057` n `13`; crypto_alt avg `-0.2286` n `240`; crypto_major avg `-0.1417` n `8`; equity avg `-0.2613` n `169`; fx avg `0.0052` n `6`; index avg `-0.0317` n `27`; metal avg `0.0072` n `21`; unknown avg `0.3805` n `1279`
- 1h: commodity avg `0.012` n `13`; crypto_alt avg `-0.0962` n `240`; crypto_major avg `0.1249` n `8`; equity avg `-0.1743` n `169`; fx avg `-0.0211` n `6`; index avg `0.006` n `27`; metal avg `-0.0505` n `21`; unknown avg `-0.2893` n `1265`
- 4h: commodity avg `-0.1701` n `13`; crypto_alt avg `-0.1885` n `240`; crypto_major avg `0.4388` n `8`; equity avg `1.0289` n `169`; fx avg `-0.079` n `6`; index avg `0.1055` n `27`; metal avg `-0.0906` n `21`; unknown avg `0.4317` n `1249`
- 24h: commodity avg `0.0286` n `13`; crypto_alt avg `-0.4954` n `240`; crypto_major avg `-0.5169` n `8`; equity avg `0.2596` n `169`; fx avg `-0.0857` n `6`; index avg `0.0656` n `27`; metal avg `-0.608` n `21`; unknown avg `1.2939` n `1017`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1656`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.121`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1126`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1051`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1048`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1028`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0935`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal

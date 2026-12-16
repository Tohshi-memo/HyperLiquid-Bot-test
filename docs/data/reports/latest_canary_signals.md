# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T10:52:34.673755+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0252` n `13`; crypto_alt avg `-0.1395` n `240`; crypto_major avg `0.0626` n `8`; equity avg `-0.0294` n `169`; fx avg `-0.0147` n `6`; index avg `0.0021` n `27`; metal avg `-0.0002` n `21`; unknown avg `-0.2434` n `1280`
- 1h: commodity avg `-0.0005` n `13`; crypto_alt avg `0.1282` n `240`; crypto_major avg `-0.1314` n `8`; equity avg `-0.3893` n `169`; fx avg `-0.013` n `6`; index avg `-0.0488` n `27`; metal avg `-0.0827` n `21`; unknown avg `-0.2618` n `1264`
- 4h: commodity avg `-0.0517` n `13`; crypto_alt avg `-0.3577` n `240`; crypto_major avg `-0.5956` n `8`; equity avg `-0.2375` n `169`; fx avg `0.0028` n `6`; index avg `-0.0141` n `27`; metal avg `-0.2955` n `21`; unknown avg `0.059` n `1204`
- 24h: commodity avg `0.1483` n `13`; crypto_alt avg `0.3594` n `240`; crypto_major avg `-0.4923` n `8`; equity avg `0.4733` n `169`; fx avg `0.1003` n `6`; index avg `-0.0568` n `27`; metal avg `-0.4539` n `21`; unknown avg `43.8086` n `1148`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1848`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1596`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1589`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1387`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1346`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1196`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.111`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0726`, n `668`, weak_sample_signal

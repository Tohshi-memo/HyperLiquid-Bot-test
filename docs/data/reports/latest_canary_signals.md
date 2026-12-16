# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T13:52:28.324196+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0018` n `13`; crypto_alt avg `0.0026` n `240`; crypto_major avg `-0.1071` n `8`; equity avg `-0.0216` n `169`; fx avg `0.0161` n `6`; index avg `0.001` n `27`; metal avg `0.1608` n `21`; unknown avg `0.1256` n `1281`
- 1h: commodity avg `0.3474` n `13`; crypto_alt avg `0.0379` n `240`; crypto_major avg `-0.5755` n `8`; equity avg `0.0674` n `169`; fx avg `0.0404` n `6`; index avg `-0.0145` n `27`; metal avg `-0.068` n `21`; unknown avg `0.2487` n `1263`
- 4h: commodity avg `0.5267` n `13`; crypto_alt avg `0.2264` n `240`; crypto_major avg `-0.5186` n `8`; equity avg `0.4964` n `169`; fx avg `-0.0657` n `6`; index avg `0.0248` n `27`; metal avg `0.0368` n `21`; unknown avg `3.8822` n `1250`
- 24h: commodity avg `0.5059` n `13`; crypto_alt avg `-0.2961` n `240`; crypto_major avg `-2.2779` n `8`; equity avg `1.0089` n `169`; fx avg `0.0271` n `6`; index avg `-0.0238` n `27`; metal avg `-0.2413` n `21`; unknown avg `44.0405` n `1146`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1486`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1366`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.129`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1186`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0765`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0588`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0556`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0529`, n `668`, weak_sample_signal

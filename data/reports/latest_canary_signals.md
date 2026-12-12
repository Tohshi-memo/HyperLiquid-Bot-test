# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T19:07:34.833560+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0004` n `13`; crypto_alt avg `-0.0472` n `240`; crypto_major avg `-0.0194` n `8`; equity avg `-0.0053` n `169`; fx avg `0.0049` n `6`; index avg `-0.0037` n `27`; metal avg `-0.0018` n `21`; unknown avg `7.7306` n `1266`
- 1h: commodity avg `0.0012` n `13`; crypto_alt avg `-0.4362` n `240`; crypto_major avg `-0.3825` n `8`; equity avg `0.01` n `169`; fx avg `0.0034` n `6`; index avg `-0.0005` n `27`; metal avg `0.0039` n `21`; unknown avg `7.4297` n `1264`
- 4h: commodity avg `-0.0345` n `13`; crypto_alt avg `-0.1544` n `240`; crypto_major avg `-0.908` n `8`; equity avg `-0.0646` n `169`; fx avg `0.0077` n `6`; index avg `-0.0148` n `27`; metal avg `0.0004` n `21`; unknown avg `122.717` n `1220`
- 24h: commodity avg `-0.2579` n `13`; crypto_alt avg `-0.3961` n `240`; crypto_major avg `0.9939` n `8`; equity avg `0.3392` n `169`; fx avg `-0.0161` n `6`; index avg `-0.0295` n `27`; metal avg `0.0423` n `21`; unknown avg `0.3797` n `1077`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1626`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1369`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1163`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0978`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0889`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal

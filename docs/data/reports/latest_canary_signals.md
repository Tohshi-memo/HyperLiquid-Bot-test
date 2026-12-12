# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T07:22:30.380101+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0113` n `13`; crypto_alt avg `0.0586` n `240`; crypto_major avg `0.1615` n `8`; equity avg `-0.0029` n `169`; fx avg `0.0032` n `6`; index avg `0.0038` n `27`; metal avg `0.0026` n `21`; unknown avg `0.0029` n `1277`
- 1h: commodity avg `-0.0249` n `13`; crypto_alt avg `-0.1475` n `240`; crypto_major avg `0.1041` n `8`; equity avg `0.0791` n `169`; fx avg `0.001` n `6`; index avg `0.0118` n `27`; metal avg `-0.0095` n `21`; unknown avg `-0.2129` n `1257`
- 4h: commodity avg `-0.0801` n `13`; crypto_alt avg `-0.0617` n `240`; crypto_major avg `0.6723` n `8`; equity avg `0.111` n `169`; fx avg `-0.0014` n `6`; index avg `0.0021` n `27`; metal avg `0.0133` n `21`; unknown avg `0.0253` n `1219`
- 24h: commodity avg `-0.87` n `13`; crypto_alt avg `1.1335` n `240`; crypto_major avg `1.1878` n `8`; equity avg `2.1406` n `169`; fx avg `-0.0614` n `6`; index avg `0.3159` n `27`; metal avg `0.4841` n `21`; unknown avg `6.7838` n `976`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1696`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1143`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.107`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1065`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1041`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0917`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T10:22:25.583665+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0468` n `13`; crypto_alt avg `-0.0116` n `240`; crypto_major avg `0.1678` n `8`; equity avg `-0.0476` n `170`; fx avg `0.0153` n `6`; index avg `-0.0022` n `27`; metal avg `0.0077` n `21`; unknown avg `0.5235` n `1280`
- 1h: commodity avg `-0.0004` n `13`; crypto_alt avg `0.1176` n `240`; crypto_major avg `0.5359` n `8`; equity avg `0.1171` n `170`; fx avg `-0.0196` n `6`; index avg `0.0249` n `27`; metal avg `0.0197` n `21`; unknown avg `0.8474` n `1262`
- 4h: commodity avg `-0.0693` n `13`; crypto_alt avg `0.5102` n `240`; crypto_major avg `0.6128` n `8`; equity avg `0.8448` n `170`; fx avg `0.0252` n `6`; index avg `0.1034` n `27`; metal avg `0.0691` n `21`; unknown avg `0.041` n `1168`
- 24h: commodity avg `0.9526` n `13`; crypto_alt avg `2.5002` n `240`; crypto_major avg `2.5577` n `8`; equity avg `4.3241` n `170`; fx avg `-0.1669` n `6`; index avg `0.3974` n `27`; metal avg `0.679` n `21`; unknown avg `2.5592` n `1101`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1777`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0973`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0682`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0649`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0573`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0468`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0456`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T09:52:23.101948+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0061` n `13`; crypto_alt avg `-0.0531` n `240`; crypto_major avg `0.0693` n `8`; equity avg `0.0266` n `169`; fx avg `-0.0063` n `6`; index avg `-0.0013` n `27`; metal avg `0.0064` n `21`; unknown avg `0.197` n `1251`
- 1h: commodity avg `0.0024` n `13`; crypto_alt avg `0.3702` n `240`; crypto_major avg `0.4023` n `8`; equity avg `0.0655` n `169`; fx avg `-0.0057` n `6`; index avg `-0.0001` n `27`; metal avg `0.031` n `21`; unknown avg `0.1065` n `1237`
- 4h: commodity avg `0.0072` n `13`; crypto_alt avg `1.4292` n `240`; crypto_major avg `1.1043` n `8`; equity avg `0.158` n `169`; fx avg `0.0025` n `6`; index avg `-0.0029` n `27`; metal avg `0.0397` n `21`; unknown avg `0.1104` n `1175`
- 24h: commodity avg `0.0535` n `13`; crypto_alt avg `1.2638` n `240`; crypto_major avg `1.147` n `8`; equity avg `0.1454` n `169`; fx avg `0.068` n `6`; index avg `-0.0798` n `27`; metal avg `0.0287` n `21`; unknown avg `252.1046` n `1039`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.14`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1145`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0952`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0914`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0684`, n `668`, weak_sample_signal

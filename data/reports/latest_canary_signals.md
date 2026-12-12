# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T05:52:28.159599+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0027` n `13`; crypto_alt avg `-0.1068` n `240`; crypto_major avg `-0.1244` n `8`; equity avg `-0.0347` n `169`; fx avg `0.0006` n `6`; index avg `-0.0046` n `27`; metal avg `0.002` n `21`; unknown avg `-0.0651` n `1277`
- 1h: commodity avg `0.0031` n `13`; crypto_alt avg `-0.3465` n `240`; crypto_major avg `-0.1644` n `8`; equity avg `-0.1208` n `169`; fx avg `-0.0035` n `6`; index avg `-0.0053` n `27`; metal avg `0.0112` n `21`; unknown avg `0.5106` n `1263`
- 4h: commodity avg `-0.0819` n `13`; crypto_alt avg `0.0083` n `240`; crypto_major avg `0.3002` n `8`; equity avg `-0.004` n `169`; fx avg `0.0147` n `6`; index avg `-0.0099` n `27`; metal avg `0.0244` n `21`; unknown avg `-0.187` n `1243`
- 24h: commodity avg `-0.9517` n `13`; crypto_alt avg `0.9826` n `240`; crypto_major avg `0.8951` n `8`; equity avg `1.9584` n `169`; fx avg `-0.066` n `6`; index avg `0.2773` n `27`; metal avg `0.6284` n `21`; unknown avg `479.1153` n `952`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.171`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1159`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1079`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1077`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0933`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0923`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0903`, n `668`, weak_sample_signal

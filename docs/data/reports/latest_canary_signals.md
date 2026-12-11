# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T20:52:29.749163+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0058` n `13`; crypto_alt avg `-0.0148` n `240`; crypto_major avg `-0.0304` n `8`; equity avg `-0.1994` n `169`; fx avg `-0.0087` n `6`; index avg `-0.021` n `27`; metal avg `-0.031` n `21`; unknown avg `0.6372` n `1271`
- 1h: commodity avg `-0.0493` n `13`; crypto_alt avg `-0.173` n `240`; crypto_major avg `-0.0293` n `8`; equity avg `-0.3017` n `169`; fx avg `0.002` n `6`; index avg `-0.0394` n `27`; metal avg `-0.025` n `21`; unknown avg `30.3478` n `1245`
- 4h: commodity avg `-0.2037` n `13`; crypto_alt avg `0.4736` n `240`; crypto_major avg `0.5575` n `8`; equity avg `-0.5552` n `169`; fx avg `-0.0026` n `6`; index avg `-0.0576` n `27`; metal avg `0.0774` n `21`; unknown avg `22.835` n `1243`
- 24h: commodity avg `-1.4106` n `13`; crypto_alt avg `-0.4088` n `240`; crypto_major avg `-1.8193` n `8`; equity avg `-0.166` n `169`; fx avg `-0.026` n `6`; index avg `0.0262` n `27`; metal avg `0.0531` n `21`; unknown avg `214.9623` n `1002`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1813`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1249`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1193`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1089`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1073`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1064`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0839`, n `668`, weak_sample_signal

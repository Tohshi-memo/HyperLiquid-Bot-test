# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T02:07:41.075440+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0102` n `13`; crypto_alt avg `-0.0461` n `240`; crypto_major avg `0.1531` n `8`; equity avg `0.029` n `169`; fx avg `-0.0026` n `6`; index avg `0.0057` n `27`; metal avg `0.0132` n `21`; unknown avg `-0.115` n `1261`
- 1h: commodity avg `0.0021` n `13`; crypto_alt avg `-0.1762` n `240`; crypto_major avg `0.1065` n `8`; equity avg `-0.0738` n `169`; fx avg `-0.0124` n `6`; index avg `-0.0101` n `27`; metal avg `-0.0333` n `21`; unknown avg `1.0565` n `1263`
- 4h: commodity avg `0.0355` n `13`; crypto_alt avg `0.2021` n `240`; crypto_major avg `1.0257` n `8`; equity avg `0.1498` n `169`; fx avg `-0.0199` n `6`; index avg `0.0032` n `27`; metal avg `-0.0112` n `21`; unknown avg `1.1034` n `1245`
- 24h: commodity avg `-1.1615` n `13`; crypto_alt avg `0.6148` n `240`; crypto_major avg `0.4689` n `8`; equity avg `2.4347` n `169`; fx avg `-0.1286` n `6`; index avg `0.274` n `27`; metal avg `0.6892` n `21`; unknown avg `356.5697` n `956`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1736`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1159`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1139`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1118`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1053`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal

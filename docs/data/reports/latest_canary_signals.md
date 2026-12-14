# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T20:37:27.388856+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0101` n `13`; crypto_alt avg `-0.1832` n `240`; crypto_major avg `-0.0985` n `8`; equity avg `-0.0061` n `169`; fx avg `0.0028` n `6`; index avg `-0.0037` n `27`; metal avg `0.029` n `21`; unknown avg `5.5449` n `1279`
- 1h: commodity avg `-0.0208` n `13`; crypto_alt avg `-0.5055` n `240`; crypto_major avg `-0.4716` n `8`; equity avg `-0.3179` n `169`; fx avg `0.0061` n `6`; index avg `-0.0448` n `27`; metal avg `0.0171` n `21`; unknown avg `5.4015` n `1253`
- 4h: commodity avg `0.0283` n `13`; crypto_alt avg `-1.2197` n `240`; crypto_major avg `-0.8051` n `8`; equity avg `-1.0739` n `169`; fx avg `-0.0128` n `6`; index avg `-0.1401` n `27`; metal avg `-0.0979` n `21`; unknown avg `163.0013` n `1245`
- 24h: commodity avg `-0.1265` n `13`; crypto_alt avg `-2.3324` n `240`; crypto_major avg `-2.0881` n `8`; equity avg `-1.6117` n `169`; fx avg `-0.1155` n `6`; index avg `-0.1561` n `27`; metal avg `-0.8742` n `21`; unknown avg `198.2504` n `1013`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1734`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1232`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.12`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1167`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1159`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1114`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0961`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal

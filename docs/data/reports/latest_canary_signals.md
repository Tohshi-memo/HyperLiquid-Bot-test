# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T05:37:26.736830+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0083` n `13`; crypto_alt avg `-0.1327` n `240`; crypto_major avg `0.0817` n `8`; equity avg `0.0407` n `169`; fx avg `0.0023` n `6`; index avg `0.0094` n `27`; metal avg `0.0125` n `21`; unknown avg `0.1584` n `1277`
- 1h: commodity avg `-0.0032` n `13`; crypto_alt avg `-0.1192` n `240`; crypto_major avg `0.2516` n `8`; equity avg `0.0147` n `169`; fx avg `-0.003` n `6`; index avg `0.0103` n `27`; metal avg `0.0079` n `21`; unknown avg `0.0064` n `1259`
- 4h: commodity avg `-0.0917` n `13`; crypto_alt avg `0.1906` n `240`; crypto_major avg `0.3818` n `8`; equity avg `-0.0543` n `169`; fx avg `0.0089` n `6`; index avg `-0.0162` n `27`; metal avg `-0.0104` n `21`; unknown avg `-0.3209` n `1241`
- 24h: commodity avg `-0.9624` n `13`; crypto_alt avg `1.0012` n `240`; crypto_major avg `0.9548` n `8`; equity avg `1.982` n `169`; fx avg `-0.0807` n `6`; index avg `0.273` n `27`; metal avg `0.6055` n `21`; unknown avg `479.074` n `952`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1713`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1159`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1104`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.109`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1085`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1085`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0923`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T05:37:28.292541+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0193` n `13`; crypto_alt avg `0.0244` n `240`; crypto_major avg `-0.1399` n `8`; equity avg `-0.1574` n `169`; fx avg `-0.003` n `6`; index avg `-0.0127` n `27`; metal avg `-0.1015` n `21`; unknown avg `8.5266` n `1274`
- 1h: commodity avg `-0.008` n `13`; crypto_alt avg `0.2457` n `240`; crypto_major avg `-0.3124` n `8`; equity avg `-0.445` n `169`; fx avg `0.0192` n `6`; index avg `-0.0445` n `27`; metal avg `-0.016` n `21`; unknown avg `2.9142` n `1262`
- 4h: commodity avg `0.0987` n `13`; crypto_alt avg `1.0825` n `240`; crypto_major avg `-0.2081` n `8`; equity avg `-0.1137` n `169`; fx avg `0.0021` n `6`; index avg `0.0326` n `27`; metal avg `0.2031` n `21`; unknown avg `2.8278` n `1248`
- 24h: commodity avg `-0.3291` n `13`; crypto_alt avg `1.9886` n `240`; crypto_major avg `2.2975` n `8`; equity avg `2.2764` n `169`; fx avg `0.0773` n `6`; index avg `0.1338` n `27`; metal avg `0.1095` n `21`; unknown avg `151.9983` n `1006`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1265`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.12`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1042`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0718`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0586`, n `668`, weak_sample_signal

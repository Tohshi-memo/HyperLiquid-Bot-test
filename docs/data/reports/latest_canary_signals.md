# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T20:37:31.017114+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0283` n `13`; crypto_alt avg `-0.1217` n `240`; crypto_major avg `-0.1383` n `8`; equity avg `-0.0551` n `169`; fx avg `-0.0011` n `6`; index avg `-0.0034` n `27`; metal avg `0.0343` n `21`; unknown avg `9.1817` n `1272`
- 1h: commodity avg `-0.0304` n `13`; crypto_alt avg `-0.1742` n `240`; crypto_major avg `-0.2533` n `8`; equity avg `-0.0403` n `169`; fx avg `0.0031` n `6`; index avg `-0.0032` n `27`; metal avg `0.1078` n `21`; unknown avg `1.4895` n `1242`
- 4h: commodity avg `-0.3326` n `13`; crypto_alt avg `0.1428` n `240`; crypto_major avg `-0.2806` n `8`; equity avg `-0.1161` n `169`; fx avg `0.0094` n `6`; index avg `-0.0036` n `27`; metal avg `0.1624` n `21`; unknown avg `4.5238` n `1230`
- 24h: commodity avg `-0.8641` n `13`; crypto_alt avg `-0.0011` n `240`; crypto_major avg `-1.6774` n `8`; equity avg `-4.0104` n `169`; fx avg `-0.0801` n `6`; index avg `-0.3317` n `27`; metal avg `-0.3399` n `21`; unknown avg `1.5573` n `1017`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1584`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1214`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1161`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1092`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.103`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1013`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal

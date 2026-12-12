# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T13:37:35.329695+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0055` n `13`; crypto_alt avg `-0.1141` n `240`; crypto_major avg `0.0338` n `8`; equity avg `0.0402` n `169`; fx avg `-0.0004` n `6`; index avg `0.007` n `27`; metal avg `0.0034` n `21`; unknown avg `-0.0835` n `1275`
- 1h: commodity avg `0.019` n `13`; crypto_alt avg `-0.1014` n `240`; crypto_major avg `0.3195` n `8`; equity avg `0.1501` n `169`; fx avg `0.005` n `6`; index avg `0.0094` n `27`; metal avg `0.0128` n `21`; unknown avg `158.495` n `1263`
- 4h: commodity avg `0.1631` n `13`; crypto_alt avg `-0.4834` n `240`; crypto_major avg `0.2806` n `8`; equity avg `0.1452` n `169`; fx avg `-0.0003` n `6`; index avg `0.0013` n `27`; metal avg `0.008` n `21`; unknown avg `165.2402` n `1229`
- 24h: commodity avg `-0.5803` n `13`; crypto_alt avg `-0.5995` n `240`; crypto_major avg `1.496` n `8`; equity avg `0.471` n `169`; fx avg `-0.0832` n `6`; index avg `0.128` n `27`; metal avg `-0.0168` n `21`; unknown avg `3.5744` n `1107`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1684`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1336`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1242`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1109`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0948`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T12:37:32.781859+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0174` n `13`; crypto_alt avg `-0.1579` n `240`; crypto_major avg `-0.2335` n `8`; equity avg `-0.0287` n `169`; fx avg `-0.0005` n `6`; index avg `-0.0059` n `27`; metal avg `-0.0134` n `21`; unknown avg `0.1799` n `1277`
- 1h: commodity avg `0.0121` n `13`; crypto_alt avg `-0.1393` n `240`; crypto_major avg `-0.2198` n `8`; equity avg `-0.0576` n `169`; fx avg `0.0057` n `6`; index avg `-0.0086` n `27`; metal avg `-0.0134` n `21`; unknown avg `25.9795` n `1231`
- 4h: commodity avg `0.112` n `13`; crypto_alt avg `-0.3759` n `240`; crypto_major avg `0.1697` n `8`; equity avg `0.119` n `169`; fx avg `-0.004` n `6`; index avg `0.0097` n `27`; metal avg `0.0034` n `21`; unknown avg `26.1362` n `1231`
- 24h: commodity avg `-0.4951` n `13`; crypto_alt avg `-0.4312` n `240`; crypto_major avg `0.978` n `8`; equity avg `0.2505` n `169`; fx avg `-0.0989` n `6`; index avg `0.0962` n `27`; metal avg `-0.0521` n `21`; unknown avg `3.5097` n `1107`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1685`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1268`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1227`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1008`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.097`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0955`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal

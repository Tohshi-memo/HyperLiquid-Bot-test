# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T23:07:27.834932+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.013` n `13`; crypto_alt avg `-0.1761` n `240`; crypto_major avg `-0.1954` n `8`; equity avg `-0.0977` n `169`; fx avg `0.0047` n `6`; index avg `-0.0126` n `27`; metal avg `-0.0162` n `21`; unknown avg `0.4818` n `1254`
- 1h: commodity avg `-0.0571` n `13`; crypto_alt avg `-0.2514` n `240`; crypto_major avg `-0.0814` n `8`; equity avg `-0.0669` n `169`; fx avg `0.0034` n `6`; index avg `-0.0093` n `27`; metal avg `-0.0085` n `21`; unknown avg `-0.032` n `1258`
- 4h: commodity avg `-0.0173` n `13`; crypto_alt avg `0.0173` n `240`; crypto_major avg `0.3382` n `8`; equity avg `-0.0594` n `169`; fx avg `0.0075` n `6`; index avg `-0.006` n `27`; metal avg `-0.0038` n `21`; unknown avg `4.1413` n `1174`
- 24h: commodity avg `-0.0472` n `13`; crypto_alt avg `-0.3965` n `240`; crypto_major avg `0.9758` n `8`; equity avg `0.2479` n `169`; fx avg `0.0388` n `6`; index avg `-0.0237` n `27`; metal avg `0.0241` n `21`; unknown avg `108.7033` n `1103`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1596`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1422`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1102`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1001`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal

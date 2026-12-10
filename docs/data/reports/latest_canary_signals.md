# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T05:22:29.893326+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0088` n `13`; crypto_alt avg `0.0146` n `240`; crypto_major avg `-0.1461` n `8`; equity avg `0.0066` n `169`; fx avg `0.0144` n `6`; index avg `0.0081` n `27`; metal avg `0.0052` n `21`; unknown avg `0.6094` n `1274`
- 1h: commodity avg `0.0381` n `13`; crypto_alt avg `0.1315` n `240`; crypto_major avg `-0.2087` n `8`; equity avg `-0.2028` n `169`; fx avg `0.0211` n `6`; index avg `-0.0211` n `27`; metal avg `0.0737` n `21`; unknown avg `2.5942` n `1258`
- 4h: commodity avg `0.0167` n `13`; crypto_alt avg `0.8836` n `240`; crypto_major avg `-0.4209` n `8`; equity avg `-0.4544` n `169`; fx avg `0.0287` n `6`; index avg `-0.0067` n `27`; metal avg `0.2359` n `21`; unknown avg `2.5909` n `1246`
- 24h: commodity avg `-0.3094` n `13`; crypto_alt avg `2.212` n `240`; crypto_major avg `2.7099` n `8`; equity avg `2.6063` n `169`; fx avg `0.0956` n `6`; index avg `0.1592` n `27`; metal avg `0.2912` n `21`; unknown avg `152.4937` n `1006`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1249`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1193`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0933`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0922`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0798`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0586`, n `668`, weak_sample_signal

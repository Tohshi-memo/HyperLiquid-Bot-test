# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T01:37:33.919627+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1009` n `13`; crypto_alt avg `-0.1713` n `240`; crypto_major avg `-0.3534` n `8`; equity avg `-0.4989` n `169`; fx avg `0.0237` n `6`; index avg `-0.0518` n `27`; metal avg `-0.069` n `21`; unknown avg `0.1951` n `1272`
- 1h: commodity avg `-0.268` n `13`; crypto_alt avg `-0.7002` n `240`; crypto_major avg `-0.9571` n `8`; equity avg `-1.7128` n `169`; fx avg `0.0343` n `6`; index avg `-0.1782` n `27`; metal avg `-0.5908` n `21`; unknown avg `1.6538` n `1256`
- 4h: commodity avg `-0.3754` n `13`; crypto_alt avg `-0.3468` n `240`; crypto_major avg `-1.098` n `8`; equity avg `-1.1718` n `169`; fx avg `-0.0173` n `6`; index avg `-0.1709` n `27`; metal avg `-0.6643` n `21`; unknown avg `1.5906` n `1186`
- 24h: commodity avg `-0.5101` n `13`; crypto_alt avg `0.5127` n `240`; crypto_major avg `2.5732` n `8`; equity avg `1.8903` n `169`; fx avg `0.0956` n `6`; index avg `0.0541` n `27`; metal avg `0.1477` n `21`; unknown avg `152.9137` n `1006`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1271`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1102`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0965`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0895`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0843`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal

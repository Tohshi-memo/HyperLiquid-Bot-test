# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T09:22:31.369827+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0315` n `13`; crypto_alt avg `0.1501` n `240`; crypto_major avg `0.338` n `8`; equity avg `0.4746` n `169`; fx avg `0.0055` n `6`; index avg `0.0441` n `27`; metal avg `0.1582` n `21`; unknown avg `1.0307` n `1274`
- 1h: commodity avg `0.0805` n `13`; crypto_alt avg `0.358` n `240`; crypto_major avg `0.4052` n `8`; equity avg `0.6584` n `169`; fx avg `0.032` n `6`; index avg `0.0799` n `27`; metal avg `0.2088` n `21`; unknown avg `2.1695` n `1172`
- 4h: commodity avg `-0.2759` n `13`; crypto_alt avg `-0.3577` n `240`; crypto_major avg `-0.4037` n `8`; equity avg `0.2158` n `169`; fx avg `0.0495` n `6`; index avg `-0.0023` n `27`; metal avg `0.5568` n `21`; unknown avg `13.3146` n `1042`
- 24h: commodity avg `-0.3328` n `13`; crypto_alt avg `-2.5874` n `240`; crypto_major avg `-2.5284` n `8`; equity avg `-3.5203` n `169`; fx avg `-0.0746` n `6`; index avg `-0.53` n `27`; metal avg `-0.4656` n `21`; unknown avg `-0.0316` n `996`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1617`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1606`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1373`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1192`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1168`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1161`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal

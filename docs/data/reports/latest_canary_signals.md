# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T00:07:36.967748+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0093` n `13`; crypto_alt avg `-0.0989` n `240`; crypto_major avg `-0.3842` n `8`; equity avg `-0.0184` n `169`; fx avg `-0.0125` n `6`; index avg `-0.0001` n `27`; metal avg `-0.0759` n `21`; unknown avg `0.0405` n `1244`
- 1h: commodity avg `0.0239` n `13`; crypto_alt avg `0.5763` n `240`; crypto_major avg `-0.0056` n `8`; equity avg `0.0869` n `169`; fx avg `-0.0006` n `6`; index avg `0.0158` n `27`; metal avg `-0.01` n `21`; unknown avg `4.0566` n `1246`
- 4h: commodity avg `0.0243` n `13`; crypto_alt avg `0.9356` n `240`; crypto_major avg `0.3751` n `8`; equity avg `1.4599` n `169`; fx avg `0.0082` n `6`; index avg `0.1021` n `27`; metal avg `0.1931` n `21`; unknown avg `87.4264` n `1144`
- 24h: commodity avg `-0.1392` n `13`; crypto_alt avg `1.2583` n `240`; crypto_major avg `3.8006` n `8`; equity avg `3.9943` n `169`; fx avg `0.0781` n `6`; index avg `0.2926` n `27`; metal avg `0.6468` n `21`; unknown avg `152.2035` n `1014`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1182`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0935`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0758`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0719`, n `668`, weak_sample_signal

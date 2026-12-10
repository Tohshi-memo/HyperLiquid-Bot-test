# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T20:37:31.408262+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.018` n `13`; crypto_alt avg `-0.1315` n `240`; crypto_major avg `-0.1649` n `8`; equity avg `0.1641` n `169`; fx avg `-0.0218` n `6`; index avg `0.0172` n `27`; metal avg `-0.0185` n `21`; unknown avg `131.6451` n `1264`
- 1h: commodity avg `0.0038` n `13`; crypto_alt avg `-0.3153` n `240`; crypto_major avg `-0.0397` n `8`; equity avg `0.0989` n `169`; fx avg `-0.0126` n `6`; index avg `-0.0178` n `27`; metal avg `-0.0639` n `21`; unknown avg `8.1001` n `1236`
- 4h: commodity avg `0.1146` n `13`; crypto_alt avg `-0.4751` n `240`; crypto_major avg `-0.54` n `8`; equity avg `-0.9235` n `169`; fx avg `-0.0836` n `6`; index avg `-0.1283` n `27`; metal avg `-0.2928` n `21`; unknown avg `3.9535` n `1236`
- 24h: commodity avg `0.2657` n `13`; crypto_alt avg `0.3759` n `240`; crypto_major avg `-1.6964` n `8`; equity avg `-1.646` n `169`; fx avg `-0.1932` n `6`; index avg `-0.2581` n `27`; metal avg `-0.7756` n `21`; unknown avg `226.6649` n `1066`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1718`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1428`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1267`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0973`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0773`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0719`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0699`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.062`, n `668`, weak_sample_signal

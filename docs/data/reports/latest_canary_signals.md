# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T03:40:28.262787+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0102` n `13`; crypto_alt avg `0.1563` n `240`; crypto_major avg `0.28` n `8`; equity avg `0.4241` n `169`; fx avg `-0.0104` n `6`; index avg `0.0539` n `27`; metal avg `0.0708` n `21`; unknown avg `0.9997` n `1266`
- 1h: commodity avg `-0.0348` n `13`; crypto_alt avg `-0.1107` n `240`; crypto_major avg `-0.0482` n `8`; equity avg `0.6031` n `169`; fx avg `-0.0432` n `6`; index avg `0.0711` n `27`; metal avg `0.0928` n `21`; unknown avg `2.1691` n `1250`
- 4h: commodity avg `-0.3026` n `13`; crypto_alt avg `-0.3111` n `240`; crypto_major avg `-0.2933` n `8`; equity avg `-0.229` n `169`; fx avg `0.0444` n `6`; index avg `-0.0772` n `27`; metal avg `-0.2815` n `21`; unknown avg `3.9006` n `1234`
- 24h: commodity avg `-0.0816` n `13`; crypto_alt avg `-2.399` n `240`; crypto_major avg `-3.3142` n `8`; equity avg `-4.0436` n `169`; fx avg `-0.1302` n `6`; index avg `-0.5146` n `27`; metal avg `-1.2772` n `21`; unknown avg `581.2912` n `1004`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1908`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1417`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1264`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.114`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1023`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0772`, n `668`, weak_sample_signal

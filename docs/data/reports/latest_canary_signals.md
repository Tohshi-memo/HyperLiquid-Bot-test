# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T18:52:31.165552+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0021` n `13`; crypto_alt avg `-0.0192` n `240`; crypto_major avg `0.0297` n `8`; equity avg `-0.0208` n `169`; fx avg `0.0008` n `6`; index avg `0.0015` n `27`; metal avg `0.0023` n `21`; unknown avg `0.0547` n `1276`
- 1h: commodity avg `0.0088` n `13`; crypto_alt avg `-0.3798` n `240`; crypto_major avg `-0.4242` n `8`; equity avg `0.0112` n `169`; fx avg `0.0097` n `6`; index avg `0.0013` n `27`; metal avg `0.0103` n `21`; unknown avg `-0.0589` n `1244`
- 4h: commodity avg `0.0185` n `13`; crypto_alt avg `-0.1622` n `240`; crypto_major avg `-0.9338` n `8`; equity avg `-0.0771` n `169`; fx avg `0.0004` n `6`; index avg `-0.0155` n `27`; metal avg `0.0015` n `21`; unknown avg `122.6982` n `1219`
- 24h: commodity avg `-0.2459` n `13`; crypto_alt avg `-0.3671` n `240`; crypto_major avg `1.0381` n `8`; equity avg `0.0772` n `169`; fx avg `-0.0153` n `6`; index avg `-0.0543` n `27`; metal avg `0.0528` n `21`; unknown avg `0.4049` n `1077`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1629`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1353`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1162`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.112`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1089`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0982`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0944`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal

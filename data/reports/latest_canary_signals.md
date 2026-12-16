# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T23:37:33.931043+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0136` n `13`; crypto_alt avg `-0.0159` n `240`; crypto_major avg `-0.1634` n `8`; equity avg `-0.1457` n `170`; fx avg `0.0006` n `6`; index avg `-0.0277` n `27`; metal avg `-0.0467` n `21`; unknown avg `0.3345` n `1278`
- 1h: commodity avg `-0.0378` n `13`; crypto_alt avg `-0.0622` n `240`; crypto_major avg `-0.3293` n `8`; equity avg `-0.0276` n `170`; fx avg `-0.0163` n `6`; index avg `-0.0247` n `27`; metal avg `0.0914` n `21`; unknown avg `0.3617` n `1234`
- 4h: commodity avg `0.1623` n `13`; crypto_alt avg `0.7883` n `240`; crypto_major avg `0.6928` n `8`; equity avg `0.8366` n `170`; fx avg `0.0065` n `6`; index avg `0.0425` n `27`; metal avg `0.2326` n `21`; unknown avg `0.4655` n `1174`
- 24h: commodity avg `0.881` n `13`; crypto_alt avg `0.2237` n `240`; crypto_major avg `-0.5922` n `8`; equity avg `4.0407` n `170`; fx avg `-0.0088` n `6`; index avg `0.4203` n `27`; metal avg `-0.0882` n `21`; unknown avg `2.2511` n `1101`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1575`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0835`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0674`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0627`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.056`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0556`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0491`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0426`, n `668`, weak_sample_signal

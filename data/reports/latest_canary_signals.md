# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T13:52:40.588750+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0313` n `13`; crypto_alt avg `-0.0888` n `240`; crypto_major avg `0.0015` n `8`; equity avg `-0.3832` n `169`; fx avg `-0.0063` n `6`; index avg `-0.0365` n `27`; metal avg `-0.0781` n `21`; unknown avg `0.1262` n `1272`
- 1h: commodity avg `0.016` n `13`; crypto_alt avg `0.0813` n `240`; crypto_major avg `0.0085` n `8`; equity avg `-0.2647` n `169`; fx avg `-0.0232` n `6`; index avg `-0.0288` n `27`; metal avg `-0.0383` n `21`; unknown avg `-0.2635` n `1260`
- 4h: commodity avg `0.3239` n `13`; crypto_alt avg `0.5281` n `240`; crypto_major avg `0.6949` n `8`; equity avg `0.118` n `169`; fx avg `-0.0375` n `6`; index avg `-0.0107` n `27`; metal avg `0.1681` n `21`; unknown avg `-0.1592` n `1244`
- 24h: commodity avg `-0.0107` n `13`; crypto_alt avg `0.3393` n `240`; crypto_major avg `-1.5677` n `8`; equity avg `0.7672` n `169`; fx avg `-0.0911` n `6`; index avg `-0.0215` n `27`; metal avg `-0.1184` n `21`; unknown avg `79.4688` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1422`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1111`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0785`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0631`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0552`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0497`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0491`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0461`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T11:22:25.920762+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0058` n `13`; crypto_alt avg `-0.1363` n `240`; crypto_major avg `-0.3169` n `8`; equity avg `-0.0506` n `169`; fx avg `0.0004` n `6`; index avg `-0.0061` n `27`; metal avg `-0.0235` n `21`; unknown avg `-0.1321` n `1266`
- 1h: commodity avg `-0.0676` n `13`; crypto_alt avg `-0.6553` n `240`; crypto_major avg `-1.0272` n `8`; equity avg `-0.361` n `169`; fx avg `0.0171` n `6`; index avg `-0.0297` n `27`; metal avg `-0.1681` n `21`; unknown avg `-0.4696` n `1258`
- 4h: commodity avg `-0.1989` n `13`; crypto_alt avg `-0.5558` n `240`; crypto_major avg `-0.7603` n `8`; equity avg `-0.3511` n `169`; fx avg `0.0136` n `6`; index avg `-0.0027` n `27`; metal avg `-0.0835` n `21`; unknown avg `149.7684` n `1078`
- 24h: commodity avg `-0.0494` n `13`; crypto_alt avg `2.9777` n `240`; crypto_major avg `3.7363` n `8`; equity avg `-0.8621` n `169`; fx avg `-0.0464` n `6`; index avg `0.0113` n `27`; metal avg `-0.1093` n `21`; unknown avg `157.1342` n `1027`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1523`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1255`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1223`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1054`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0851`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal

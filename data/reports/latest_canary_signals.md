# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T05:07:26.538305+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0387` n `13`; crypto_alt avg `0.256` n `239`; crypto_major avg `0.3928` n `8`; equity avg `0.233` n `168`; fx avg `0.0003` n `6`; index avg `0.0213` n `27`; metal avg `0.0139` n `21`; unknown avg `0.5286` n `1251`
- 1h: commodity avg `0.0762` n `13`; crypto_alt avg `0.2256` n `239`; crypto_major avg `0.3286` n `8`; equity avg `0.3205` n `168`; fx avg `-0.0107` n `6`; index avg `0.0265` n `27`; metal avg `0.0316` n `21`; unknown avg `2.1323` n `1253`
- 4h: commodity avg `0.4758` n `13`; crypto_alt avg `0.5304` n `239`; crypto_major avg `1.1424` n `8`; equity avg `0.3824` n `168`; fx avg `-0.0934` n `6`; index avg `0.0855` n `27`; metal avg `-0.0077` n `21`; unknown avg `3.8628` n `1235`
- 24h: commodity avg `0.1932` n `13`; crypto_alt avg `1.0427` n `239`; crypto_major avg `2.695` n `8`; equity avg `2.2121` n `168`; fx avg `-0.0862` n `6`; index avg `0.2867` n `27`; metal avg `0.154` n `20`; unknown avg `236.5958` n `970`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1464`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1371`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1167`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1126`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.085`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.072`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0688`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T00:07:26.519041+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0341` n `13`; crypto_alt avg `0.1313` n `240`; crypto_major avg `0.1346` n `8`; equity avg `0.0637` n `212`; fx avg `0.0112` n `6`; index avg `0.009` n `27`; metal avg `0.0019` n `21`; unknown avg `3.9589` n `1425`
- 1h: commodity avg `0.0115` n `13`; crypto_alt avg `-0.0793` n `240`; crypto_major avg `-0.0761` n `8`; equity avg `-0.0639` n `212`; fx avg `0.0114` n `6`; index avg `0.0009` n `27`; metal avg `-0.0336` n `21`; unknown avg `3.5538` n `1424`
- 4h: commodity avg `0.0753` n `13`; crypto_alt avg `0.5428` n `240`; crypto_major avg `0.3118` n `8`; equity avg `0.061` n `212`; fx avg `0.0211` n `6`; index avg `0.0222` n `27`; metal avg `-0.0619` n `21`; unknown avg `1.0427` n `1172`
- 24h: commodity avg `0.9812` n `13`; crypto_alt avg `-0.6122` n `240`; crypto_major avg `0.0098` n `8`; equity avg `-1.0706` n `212`; fx avg `-0.0766` n `6`; index avg `-0.1067` n `27`; metal avg `1.309` n `21`; unknown avg `0.8138` n `1105`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1387`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1347`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1342`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1278`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1243`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1127`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1114`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1087`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0911`, n `668`, weak_sample_signal

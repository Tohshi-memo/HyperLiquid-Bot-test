# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T16:07:37.338654+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0032` n `13`; crypto_alt avg `0.1283` n `239`; crypto_major avg `-0.0373` n `8`; equity avg `0.2167` n `168`; fx avg `-0.0112` n `6`; index avg `0.0016` n `27`; metal avg `-0.0246` n `21`; unknown avg `-0.0133` n `1247`
- 1h: commodity avg `0.0756` n `13`; crypto_alt avg `0.0624` n `239`; crypto_major avg `0.0215` n `8`; equity avg `0.0531` n `168`; fx avg `-0.0169` n `6`; index avg `-0.009` n `27`; metal avg `-0.0322` n `21`; unknown avg `2.4131` n `1251`
- 4h: commodity avg `0.0654` n `13`; crypto_alt avg `-0.5815` n `239`; crypto_major avg `-0.3624` n `8`; equity avg `1.1321` n `168`; fx avg `-0.1214` n `6`; index avg `0.064` n `27`; metal avg `-0.1556` n `21`; unknown avg `5.0534` n `1247`
- 24h: commodity avg `0.1422` n `13`; crypto_alt avg `-0.8778` n `239`; crypto_major avg `-1.0825` n `8`; equity avg `1.8213` n `168`; fx avg `-0.2726` n `6`; index avg `0.215` n `27`; metal avg `-0.3938` n `20`; unknown avg `10.2295` n `1021`

## Correlations

- risk_on_score -> commodity_forward_1h_return_pct: corr `0.1241`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1158`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1126`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1045`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1038`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `0.0638`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0636`, n `668`, weak_sample_signal

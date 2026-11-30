# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T11:07:29.979226+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0224` n `13`; crypto_alt avg `-0.1324` n `239`; crypto_major avg `-0.1548` n `8`; equity avg `-0.0085` n `168`; fx avg `-0.0132` n `6`; index avg `-0.0076` n `27`; metal avg `-0.0319` n `21`; unknown avg `0.23` n `1237`
- 1h: commodity avg `-0.0562` n `13`; crypto_alt avg `0.497` n `239`; crypto_major avg `0.3216` n `8`; equity avg `0.5865` n `168`; fx avg `-0.0178` n `6`; index avg `0.0495` n `27`; metal avg `0.0881` n `21`; unknown avg `0.1396` n `1213`
- 4h: commodity avg `-0.1051` n `13`; crypto_alt avg `-0.0571` n `239`; crypto_major avg `-0.4502` n `8`; equity avg `-0.1513` n `168`; fx avg `-0.0622` n `6`; index avg `-0.0112` n `27`; metal avg `-0.1179` n `21`; unknown avg `0.135` n `1169`
- 24h: commodity avg `0.136` n `13`; crypto_alt avg `2.6866` n `239`; crypto_major avg `2.8573` n `8`; equity avg `2.7489` n `168`; fx avg `-0.1327` n `6`; index avg `0.3689` n `27`; metal avg `0.0645` n `20`; unknown avg `6.9839` n `1018`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1454`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1356`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1156`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1148`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0784`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0713`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0691`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0646`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0596`, n `668`, weak_sample_signal

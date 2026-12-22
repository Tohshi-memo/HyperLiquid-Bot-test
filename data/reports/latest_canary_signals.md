# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T14:07:45.510986+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.092` n `13`; crypto_alt avg `0.374` n `240`; crypto_major avg `0.4878` n `8`; equity avg `0.3398` n `188`; fx avg `-0.0077` n `6`; index avg `0.0355` n `27`; metal avg `-0.0139` n `21`; unknown avg `0.3805` n `1346`
- 1h: commodity avg `-0.1181` n `13`; crypto_alt avg `0.0963` n `240`; crypto_major avg `0.4292` n `8`; equity avg `0.3979` n `188`; fx avg `0.0273` n `6`; index avg `0.0613` n `27`; metal avg `0.0294` n `21`; unknown avg `0.2132` n `1342`
- 4h: commodity avg `0.3616` n `13`; crypto_alt avg `-0.5908` n `240`; crypto_major avg `0.0477` n `8`; equity avg `-0.2083` n `188`; fx avg `-0.005` n `6`; index avg `-0.021` n `27`; metal avg `-0.1087` n `21`; unknown avg `-0.2199` n `1224`
- 24h: commodity avg `0.8632` n `13`; crypto_alt avg `-1.0637` n `240`; crypto_major avg `-0.1773` n `8`; equity avg `-2.7263` n `187`; fx avg `0.0419` n `6`; index avg `-0.2526` n `27`; metal avg `-0.4656` n `21`; unknown avg `-0.0531` n `992`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1142`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1065`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0708`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0632`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0574`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0571`, n `668`, weak_sample_signal

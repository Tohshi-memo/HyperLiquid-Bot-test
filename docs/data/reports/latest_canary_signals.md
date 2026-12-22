# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T18:37:43.655526+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0335` n `13`; crypto_alt avg `0.3084` n `240`; crypto_major avg `0.3187` n `8`; equity avg `0.248` n `188`; fx avg `-0.0012` n `6`; index avg `0.0219` n `27`; metal avg `0.0034` n `21`; unknown avg `0.5353` n `1366`
- 1h: commodity avg `-0.0256` n `13`; crypto_alt avg `0.2746` n `240`; crypto_major avg `0.5603` n `8`; equity avg `0.4277` n `188`; fx avg `0.0111` n `6`; index avg `0.055` n `27`; metal avg `0.023` n `21`; unknown avg `0.5174` n `1346`
- 4h: commodity avg `0.0864` n `13`; crypto_alt avg `-0.5993` n `240`; crypto_major avg `-0.3886` n `8`; equity avg `-0.6359` n `188`; fx avg `-0.0238` n `6`; index avg `-0.0133` n `27`; metal avg `-0.0508` n `21`; unknown avg `-0.4619` n `1332`
- 24h: commodity avg `0.8547` n `13`; crypto_alt avg `-1.1496` n `240`; crypto_major avg `-0.2061` n `8`; equity avg `-2.8059` n `188`; fx avg `0.0772` n `6`; index avg `-0.2019` n `27`; metal avg `-0.3244` n `21`; unknown avg `0.4616` n `992`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1284`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1228`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1195`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0764`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0705`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0657`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0653`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0652`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T04:37:30.986559+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0091` n `13`; crypto_alt avg `0.1882` n `240`; crypto_major avg `-0.1335` n `8`; equity avg `-0.0261` n `206`; fx avg `0.0014` n `6`; index avg `-0.0052` n `27`; metal avg `-0.0175` n `21`; unknown avg `-0.0766` n `1506`
- 1h: commodity avg `-0.1149` n `13`; crypto_alt avg `0.179` n `240`; crypto_major avg `-0.29` n `8`; equity avg `-0.075` n `206`; fx avg `-0.0203` n `6`; index avg `0.0039` n `27`; metal avg `-0.0637` n `21`; unknown avg `0.6561` n `1458`
- 4h: commodity avg `-0.1969` n `13`; crypto_alt avg `0.1239` n `240`; crypto_major avg `-0.3314` n `8`; equity avg `0.0518` n `206`; fx avg `-0.0125` n `6`; index avg `0.0243` n `27`; metal avg `-0.0683` n `21`; unknown avg `377.0312` n `1460`
- 24h: commodity avg `-0.6763` n `13`; crypto_alt avg `-0.8047` n `240`; crypto_major avg `-2.681` n `8`; equity avg `-1.5484` n `206`; fx avg `-0.1033` n `6`; index avg `-0.0609` n `27`; metal avg `-0.6152` n `21`; unknown avg `4.6753` n `1088`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1462`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1273`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1272`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0962`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal

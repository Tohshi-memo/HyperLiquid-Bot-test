# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T12:52:30.573040+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0006` n `13`; crypto_alt avg `-0.0286` n `240`; crypto_major avg `-0.0217` n `8`; equity avg `0.0491` n `206`; fx avg `-0.0141` n `6`; index avg `0.0069` n `27`; metal avg `-0.0307` n `21`; unknown avg `0.3154` n `1408`
- 1h: commodity avg `-0.0912` n `13`; crypto_alt avg `0.164` n `240`; crypto_major avg `0.0506` n `8`; equity avg `0.039` n `206`; fx avg `-0.0399` n `6`; index avg `0.0112` n `27`; metal avg `-0.0655` n `21`; unknown avg `1.0634` n `1366`
- 4h: commodity avg `-0.2223` n `13`; crypto_alt avg `-0.1969` n `240`; crypto_major avg `-0.8135` n `8`; equity avg `-0.5224` n `206`; fx avg `0.0075` n `6`; index avg `-0.0469` n `27`; metal avg `-0.2683` n `21`; unknown avg `0.9996` n `1353`
- 24h: commodity avg `-0.4711` n `13`; crypto_alt avg `1.2562` n `240`; crypto_major avg `-0.2278` n `8`; equity avg `1.3911` n `206`; fx avg `-0.1085` n `6`; index avg `0.1297` n `27`; metal avg `0.3416` n `21`; unknown avg `147.3564` n `1102`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1309`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1291`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1129`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.102`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.091`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal

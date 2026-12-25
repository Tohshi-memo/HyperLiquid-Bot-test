# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T09:52:29.941563+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0152` n `13`; crypto_alt avg `0.1769` n `240`; crypto_major avg `0.1584` n `8`; equity avg `0.0228` n `198`; fx avg `0.0` n `6`; index avg `0.0039` n `27`; metal avg `0.0013` n `21`; unknown avg `0.7948` n `1366`
- 1h: commodity avg `-0.0649` n `13`; crypto_alt avg `0.2556` n `240`; crypto_major avg `0.1704` n `8`; equity avg `-0.0289` n `198`; fx avg `-0.0018` n `6`; index avg `-0.0034` n `27`; metal avg `-0.0004` n `21`; unknown avg `1.1454` n `1346`
- 4h: commodity avg `-0.0151` n `13`; crypto_alt avg `0.639` n `240`; crypto_major avg `0.5832` n `8`; equity avg `-0.0809` n `198`; fx avg `0.0063` n `6`; index avg `-0.0262` n `27`; metal avg `0.0154` n `21`; unknown avg `18.1494` n `1272`
- 24h: commodity avg `-0.3213` n `13`; crypto_alt avg `1.6029` n `240`; crypto_major avg `1.8817` n `8`; equity avg `0.11` n `198`; fx avg `0.0512` n `6`; index avg `-0.0295` n `27`; metal avg `-0.0417` n `21`; unknown avg `-0.3218` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.137`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.097`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0754`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0734`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0699`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0668`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0647`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0601`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T19:37:33.964670+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0035` n `13`; crypto_alt avg `-0.0567` n `240`; crypto_major avg `-0.0685` n `8`; equity avg `-0.0031` n `206`; fx avg `0.0` n `6`; index avg `0.0006` n `27`; metal avg `-0.0042` n `21`; unknown avg `0.8733` n `1367`
- 1h: commodity avg `-0.0001` n `13`; crypto_alt avg `-0.0486` n `240`; crypto_major avg `-0.2518` n `8`; equity avg `0.0064` n `206`; fx avg `-0.0034` n `6`; index avg `0.0046` n `27`; metal avg `-0.01` n `21`; unknown avg `1.1533` n `1347`
- 4h: commodity avg `0.0384` n `13`; crypto_alt avg `0.0277` n `240`; crypto_major avg `0.1386` n `8`; equity avg `-0.0201` n `203`; fx avg `0.0039` n `6`; index avg `0.0051` n `27`; metal avg `-0.0154` n `21`; unknown avg `3.863` n `1285`
- 24h: commodity avg `-0.0621` n `13`; crypto_alt avg `-0.217` n `240`; crypto_major avg `-0.3109` n `8`; equity avg `0.0006` n `203`; fx avg `0.0528` n `6`; index avg `-0.0021` n `27`; metal avg `-0.0204` n `21`; unknown avg `117.6227` n `991`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1161`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0911`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0775`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0731`, n `668`, weak_sample_signal

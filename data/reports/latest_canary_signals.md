# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T08:52:43.378828+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0007` n `13`; crypto_alt avg `0.0998` n `240`; crypto_major avg `0.3244` n `8`; equity avg `-0.0189` n `198`; fx avg `-0.0015` n `6`; index avg `-0.0054` n `27`; metal avg `0.0023` n `21`; unknown avg `0.3792` n `1364`
- 1h: commodity avg `-0.001` n `13`; crypto_alt avg `0.1051` n `240`; crypto_major avg `0.2472` n `8`; equity avg `-0.0582` n `198`; fx avg `0.0135` n `6`; index avg `-0.0081` n `27`; metal avg `0.0007` n `21`; unknown avg `-0.3497` n `1296`
- 4h: commodity avg `0.0704` n `13`; crypto_alt avg `0.7914` n `240`; crypto_major avg `0.9963` n `8`; equity avg `-0.0894` n `198`; fx avg `0.0175` n `6`; index avg `-0.0343` n `27`; metal avg `0.0222` n `21`; unknown avg `19.1252` n `1272`
- 24h: commodity avg `-0.2697` n `13`; crypto_alt avg `1.6883` n `240`; crypto_major avg `1.9629` n `8`; equity avg `0.21` n `198`; fx avg `0.0609` n `6`; index avg `-0.0176` n `27`; metal avg `-0.0814` n `21`; unknown avg `0.214` n `1110`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1292`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0888`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0778`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0704`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0702`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0635`, n `668`, weak_sample_signal

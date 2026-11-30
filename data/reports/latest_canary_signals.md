# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T22:07:34.302322+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.001` n `13`; crypto_alt avg `0.3592` n `239`; crypto_major avg `0.332` n `8`; equity avg `0.1178` n `168`; fx avg `-0.0023` n `6`; index avg `0.0151` n `27`; metal avg `0.0004` n `21`; unknown avg `1.7232` n `1247`
- 1h: commodity avg `0.0193` n `13`; crypto_alt avg `0.3872` n `239`; crypto_major avg `0.4611` n `8`; equity avg `0.1418` n `168`; fx avg `-0.0029` n `6`; index avg `0.0118` n `27`; metal avg `-0.0153` n `21`; unknown avg `177.8585` n `1225`
- 4h: commodity avg `-0.1645` n `13`; crypto_alt avg `0.7931` n `239`; crypto_major avg `0.8732` n `8`; equity avg `-0.0212` n `168`; fx avg `-0.0011` n `6`; index avg `-0.0468` n `27`; metal avg `-0.0879` n `21`; unknown avg `168.8559` n `1201`
- 24h: commodity avg `-0.3731` n `13`; crypto_alt avg `1.3004` n `239`; crypto_major avg `0.9676` n `8`; equity avg `2.7576` n `168`; fx avg `-0.3124` n `6`; index avg `0.2805` n `27`; metal avg `-0.3771` n `21`; unknown avg `305.2964` n `1013`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0813`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0767`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0729`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0697`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0638`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0559`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0529`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0475`, n `668`, weak_sample_signal

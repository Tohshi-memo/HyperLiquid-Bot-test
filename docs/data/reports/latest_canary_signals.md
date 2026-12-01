# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T07:37:40.647078+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0533` n `13`; crypto_alt avg `0.2395` n `239`; crypto_major avg `0.3621` n `8`; equity avg `0.2557` n `168`; fx avg `0.0126` n `6`; index avg `0.0329` n `27`; metal avg `0.0856` n `21`; unknown avg `1.1212` n `1265`
- 1h: commodity avg `-0.0063` n `13`; crypto_alt avg `0.2589` n `239`; crypto_major avg `0.3741` n `8`; equity avg `0.164` n `168`; fx avg `0.0235` n `6`; index avg `0.0053` n `27`; metal avg `0.0552` n `21`; unknown avg `2.3483` n `1259`
- 4h: commodity avg `0.1172` n `13`; crypto_alt avg `-0.2954` n `239`; crypto_major avg `-0.1958` n `8`; equity avg `-0.7557` n `168`; fx avg `0.0632` n `6`; index avg `-0.0832` n `27`; metal avg `0.2189` n `21`; unknown avg `164.5663` n `1223`
- 24h: commodity avg `-0.086` n `13`; crypto_alt avg `2.4875` n `239`; crypto_major avg `2.0442` n `8`; equity avg `1.0746` n `168`; fx avg `-0.0832` n `6`; index avg `0.0671` n `27`; metal avg `-0.2347` n `21`; unknown avg `5.7419` n `1039`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1063`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0539`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.048`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0449`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0444`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0412`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0371`, n `668`, weak_sample_signal

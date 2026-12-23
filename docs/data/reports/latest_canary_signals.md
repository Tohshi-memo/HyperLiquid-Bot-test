# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T05:52:36.680128+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0163` n `13`; crypto_alt avg `0.0902` n `240`; crypto_major avg `0.1002` n `8`; equity avg `0.0597` n `188`; fx avg `-0.0015` n `6`; index avg `0.0144` n `27`; metal avg `-0.0279` n `21`; unknown avg `-0.1605` n `1368`
- 1h: commodity avg `-0.0477` n `13`; crypto_alt avg `-0.2907` n `240`; crypto_major avg `-0.2939` n `8`; equity avg `-0.293` n `188`; fx avg `0.0222` n `6`; index avg `-0.0268` n `27`; metal avg `0.0316` n `21`; unknown avg `2.0536` n `1350`
- 4h: commodity avg `-0.0886` n `13`; crypto_alt avg `-0.2744` n `240`; crypto_major avg `-0.4136` n `8`; equity avg `-0.365` n `188`; fx avg `-0.0318` n `6`; index avg `-0.028` n `27`; metal avg `-0.228` n `21`; unknown avg `5.2009` n `1332`
- 24h: commodity avg `0.5113` n `13`; crypto_alt avg `1.6816` n `240`; crypto_major avg `3.3944` n `8`; equity avg `-1.4426` n `188`; fx avg `0.0147` n `6`; index avg `-0.0783` n `27`; metal avg `-0.2058` n `21`; unknown avg `6.3181` n `1018`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1296`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1078`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0845`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.069`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0677`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0671`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0649`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0635`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0601`, n `668`, weak_sample_signal

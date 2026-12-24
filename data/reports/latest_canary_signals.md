# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T17:52:31.983101+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1358` n `13`; crypto_alt avg `-0.0832` n `240`; crypto_major avg `-0.1236` n `8`; equity avg `-0.1823` n `198`; fx avg `-0.0019` n `6`; index avg `-0.03` n `27`; metal avg `-0.0264` n `21`; unknown avg `1.914` n `1370`
- 1h: commodity avg `-0.0291` n `13`; crypto_alt avg `-0.3117` n `240`; crypto_major avg `-0.4901` n `8`; equity avg `-0.2515` n `198`; fx avg `0.0051` n `6`; index avg `-0.0442` n `27`; metal avg `-0.0363` n `21`; unknown avg `1.7253` n `1346`
- 4h: commodity avg `-0.0994` n `13`; crypto_alt avg `0.8775` n `240`; crypto_major avg `1.0655` n `8`; equity avg `0.4573` n `198`; fx avg `0.0234` n `6`; index avg `0.0093` n `27`; metal avg `-0.086` n `21`; unknown avg `2.3745` n `1330`
- 24h: commodity avg `-0.47` n `13`; crypto_alt avg `3.0789` n `240`; crypto_major avg `3.6556` n `8`; equity avg `1.6596` n `197`; fx avg `0.0836` n `6`; index avg `0.0897` n `27`; metal avg `0.3451` n `21`; unknown avg `25.8848` n `1073`

## Correlations

- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1351`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1341`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.103`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0692`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal

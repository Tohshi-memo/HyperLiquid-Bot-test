# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T00:52:22.871101+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0048` n `13`; crypto_alt avg `-0.0863` n `240`; crypto_major avg `0.0483` n `8`; equity avg `-0.0077` n `170`; fx avg `-0.0007` n `6`; index avg `-0.001` n `27`; metal avg `-0.0017` n `21`; unknown avg `3.3438` n `1286`
- 1h: commodity avg `-0.0043` n `13`; crypto_alt avg `0.0508` n `240`; crypto_major avg `-0.1015` n `8`; equity avg `-0.0154` n `170`; fx avg `0.0014` n `6`; index avg `-0.005` n `27`; metal avg `0.0003` n `21`; unknown avg `3.6097` n `1252`
- 4h: commodity avg `0.0299` n `13`; crypto_alt avg `0.7296` n `240`; crypto_major avg `0.2726` n `8`; equity avg `-0.037` n `170`; fx avg `0.0` n `6`; index avg `-0.0084` n `27`; metal avg `-0.0022` n `21`; unknown avg `-0.073` n `1108`
- 24h: commodity avg `-0.0439` n `13`; crypto_alt avg `1.2993` n `240`; crypto_major avg `1.2883` n `8`; equity avg `-0.095` n `170`; fx avg `0.0047` n `6`; index avg `-0.0059` n `27`; metal avg `0.0166` n `21`; unknown avg `5.3189` n `931`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0873`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0641`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0596`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T08:07:27.584853+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0019` n `13`; crypto_alt avg `-0.0373` n `240`; crypto_major avg `-0.0338` n `8`; equity avg `0.0036` n `170`; fx avg `0.0175` n `6`; index avg `0.0004` n `27`; metal avg `0.0071` n `21`; unknown avg `0.0038` n `1226`
- 1h: commodity avg `0.0186` n `13`; crypto_alt avg `0.2361` n `240`; crypto_major avg `0.3153` n `8`; equity avg `0.0331` n `170`; fx avg `-0.002` n `6`; index avg `0.0096` n `27`; metal avg `0.0061` n `21`; unknown avg `-0.0853` n `1226`
- 4h: commodity avg `-0.0305` n `13`; crypto_alt avg `0.6009` n `240`; crypto_major avg `0.7525` n `8`; equity avg `0.1225` n `170`; fx avg `-0.0082` n `6`; index avg `0.013` n `27`; metal avg `-0.0017` n `21`; unknown avg `0.3179` n `1196`
- 24h: commodity avg `0.0307` n `13`; crypto_alt avg `3.9731` n `240`; crypto_major avg `6.088` n `8`; equity avg `3.6809` n `170`; fx avg `-0.016` n `6`; index avg `0.2845` n `27`; metal avg `0.0751` n `21`; unknown avg `206.798` n `991`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0731`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0698`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0688`, n `668`, weak_sample_signal

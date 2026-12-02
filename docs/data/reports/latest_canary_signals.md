# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T16:37:36.994749+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0534` n `13`; crypto_alt avg `0.0342` n `240`; crypto_major avg `0.0298` n `8`; equity avg `0.1125` n `168`; fx avg `0.0154` n `6`; index avg `0.0131` n `27`; metal avg `-0.0189` n `21`; unknown avg `4.0072` n `1265`
- 1h: commodity avg `-0.1889` n `13`; crypto_alt avg `0.0029` n `240`; crypto_major avg `0.1637` n `8`; equity avg `-0.0039` n `168`; fx avg `-0.0187` n `6`; index avg `-0.004` n `27`; metal avg `-0.0106` n `21`; unknown avg `4.1778` n `1241`
- 4h: commodity avg `-0.312` n `13`; crypto_alt avg `-0.5117` n `240`; crypto_major avg `-0.643` n `8`; equity avg `0.5107` n `168`; fx avg `-0.1041` n `6`; index avg `-0.0033` n `27`; metal avg `0.3182` n `21`; unknown avg `3.8073` n `1237`
- 24h: commodity avg `-0.1738` n `13`; crypto_alt avg `-1.1313` n `240`; crypto_major avg `-1.2613` n `8`; equity avg `-0.4787` n `168`; fx avg `0.0093` n `6`; index avg `-0.0254` n `27`; metal avg `0.6437` n `21`; unknown avg `3.6732` n `1102`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.085`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0672`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0604`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0595`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0537`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0508`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0503`, n `668`, weak_sample_signal

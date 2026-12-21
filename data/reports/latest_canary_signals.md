# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T13:07:33.907500+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0092` n `13`; crypto_alt avg `0.1411` n `240`; crypto_major avg `0.1029` n `8`; equity avg `0.1448` n `186`; fx avg `0.0035` n `6`; index avg `0.0112` n `27`; metal avg `-0.0085` n `21`; unknown avg `0.0009` n `1273`
- 1h: commodity avg `0.0783` n `13`; crypto_alt avg `0.1355` n `240`; crypto_major avg `-0.1588` n `8`; equity avg `-0.0661` n `186`; fx avg `0.0223` n `6`; index avg `-0.0069` n `27`; metal avg `-0.0345` n `21`; unknown avg `-0.2107` n `1271`
- 4h: commodity avg `0.2669` n `13`; crypto_alt avg `-0.5726` n `240`; crypto_major avg `-0.3375` n `8`; equity avg `-0.5251` n `186`; fx avg `0.0508` n `6`; index avg `0.0011` n `27`; metal avg `-0.0342` n `21`; unknown avg `0.2508` n `1235`
- 24h: commodity avg `0.007` n `13`; crypto_alt avg `-2.8219` n `240`; crypto_major avg `-2.7822` n `8`; equity avg `0.7713` n `186`; fx avg `-0.0893` n `6`; index avg `0.1069` n `27`; metal avg `-0.091` n `21`; unknown avg `0.2929` n `861`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1191`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0716`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0687`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0571`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0559`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0555`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0535`, n `668`, weak_sample_signal

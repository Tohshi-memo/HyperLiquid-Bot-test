# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T02:07:32.658147+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.039` n `13`; crypto_alt avg `-0.008` n `240`; crypto_major avg `-0.0851` n `8`; equity avg `-0.3054` n `168`; fx avg `-0.0066` n `6`; index avg `-0.0228` n `27`; metal avg `0.0112` n `21`; unknown avg `0.7442` n `1252`
- 1h: commodity avg `0.0227` n `13`; crypto_alt avg `-0.1846` n `240`; crypto_major avg `-0.2953` n `8`; equity avg `-0.5439` n `168`; fx avg `-0.0312` n `6`; index avg `-0.0487` n `27`; metal avg `-0.0214` n `21`; unknown avg `171.8925` n `1260`
- 4h: commodity avg `0.1082` n `13`; crypto_alt avg `-0.9644` n `240`; crypto_major avg `-0.8702` n `8`; equity avg `-0.2731` n `168`; fx avg `-0.0494` n `6`; index avg `0.0501` n `27`; metal avg `-0.2797` n `21`; unknown avg `1.3703` n `1224`
- 24h: commodity avg `1.3508` n `13`; crypto_alt avg `-0.3371` n `240`; crypto_major avg `-0.2215` n `8`; equity avg `1.2984` n `168`; fx avg `0.0354` n `6`; index avg `0.1822` n `27`; metal avg `-0.026` n `21`; unknown avg `2.0301` n `1098`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.072`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.067`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `0.0567`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0542`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0487`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `-0.0482`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0473`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0472`, n `668`, weak_sample_signal

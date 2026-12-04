# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T11:52:29.056504+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0883` n `13`; crypto_alt avg `-0.161` n `240`; crypto_major avg `-0.0934` n `8`; equity avg `-0.1741` n `169`; fx avg `0.01` n `6`; index avg `-0.0091` n `27`; metal avg `0.0024` n `21`; unknown avg `1.4222` n `1257`
- 1h: commodity avg `-0.0803` n `13`; crypto_alt avg `-0.6019` n `240`; crypto_major avg `-0.1089` n `8`; equity avg `0.0026` n `169`; fx avg `0.0265` n `6`; index avg `0.0186` n `27`; metal avg `0.0943` n `21`; unknown avg `0.0834` n `1237`
- 4h: commodity avg `-0.3269` n `13`; crypto_alt avg `-0.1917` n `240`; crypto_major avg `-0.2573` n `8`; equity avg `0.8213` n `169`; fx avg `-0.0094` n `6`; index avg `0.0925` n `27`; metal avg `0.2765` n `21`; unknown avg `1.6132` n `1151`
- 24h: commodity avg `-0.5576` n `13`; crypto_alt avg `-0.6862` n `240`; crypto_major avg `-0.0982` n `8`; equity avg `-0.5296` n `169`; fx avg `-0.0438` n `6`; index avg `-0.1432` n `27`; metal avg `-0.8611` n `21`; unknown avg `160.6925` n `1090`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1008`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.088`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0827`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0713`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0679`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0621`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.062`, n `668`, weak_sample_signal

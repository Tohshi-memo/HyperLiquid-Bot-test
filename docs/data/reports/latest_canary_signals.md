# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T03:07:32.469597+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.8671` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.563` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0046` n `13`; crypto_alt avg `0.0671` n `240`; crypto_major avg `0.0604` n `8`; equity avg `0.073` n `170`; fx avg `0.0006` n `6`; index avg `0.001` n `27`; metal avg `0.0073` n `21`; unknown avg `0.004` n `1262`
- 1h: commodity avg `0.0144` n `13`; crypto_alt avg `-0.2652` n `240`; crypto_major avg `-0.5205` n `8`; equity avg `-0.1439` n `170`; fx avg `0.0002` n `6`; index avg `-0.009` n `27`; metal avg `-0.0055` n `21`; unknown avg `-0.4032` n `1266`
- 4h: commodity avg `-0.0087` n `13`; crypto_alt avg `1.4805` n `240`; crypto_major avg `1.9072` n `8`; equity avg `0.3442` n `170`; fx avg `0.0057` n `6`; index avg `0.0196` n `27`; metal avg `0.0401` n `21`; unknown avg `0.8394` n `1249`
- 24h: commodity avg `-0.0763` n `13`; crypto_alt avg `3.4085` n `240`; crypto_major avg `5.4932` n `8`; equity avg `3.5751` n `170`; fx avg `0.0026` n `6`; index avg `0.2931` n `27`; metal avg `0.0704` n `21`; unknown avg `212.4966` n `961`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1133`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0835`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0712`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0699`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0687`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0682`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T07:37:27.343572+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.012` n `13`; crypto_alt avg `-0.0078` n `240`; crypto_major avg `-0.1001` n `8`; equity avg `-0.0025` n `170`; fx avg `0.0007` n `6`; index avg `0.0006` n `27`; metal avg `0.004` n `21`; unknown avg `0.535` n `1278`
- 1h: commodity avg `-0.0256` n `13`; crypto_alt avg `0.0616` n `240`; crypto_major avg `0.1384` n `8`; equity avg `0.0016` n `170`; fx avg `-0.0017` n `6`; index avg `0.0117` n `27`; metal avg `0.0036` n `21`; unknown avg `-0.0897` n `1250`
- 4h: commodity avg `-0.1338` n `13`; crypto_alt avg `0.3811` n `240`; crypto_major avg `0.5225` n `8`; equity avg `0.1484` n `170`; fx avg `-0.0064` n `6`; index avg `0.0128` n `27`; metal avg `0.0057` n `21`; unknown avg `-0.1408` n `1212`
- 24h: commodity avg `-0.05` n `13`; crypto_alt avg `3.7546` n `240`; crypto_major avg `5.6291` n `8`; equity avg `3.954` n `170`; fx avg `0.012` n `6`; index avg `0.3009` n `27`; metal avg `0.134` n `21`; unknown avg `211.6129` n `967`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1111`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0818`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0687`, n `668`, weak_sample_signal

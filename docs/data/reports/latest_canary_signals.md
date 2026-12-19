# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T15:07:27.067279+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0023` n `13`; crypto_alt avg `-0.0075` n `240`; crypto_major avg `0.1242` n `8`; equity avg `0.0347` n `170`; fx avg `0.0007` n `6`; index avg `0.0008` n `27`; metal avg `0.0014` n `21`; unknown avg `0.0582` n `1270`
- 1h: commodity avg `-0.0074` n `13`; crypto_alt avg `0.0518` n `240`; crypto_major avg `0.244` n `8`; equity avg `0.0027` n `170`; fx avg `0.004` n `6`; index avg `-0.003` n `27`; metal avg `0.0045` n `21`; unknown avg `0.1124` n `1272`
- 4h: commodity avg `0.0154` n `13`; crypto_alt avg `-0.1541` n `240`; crypto_major avg `0.0237` n `8`; equity avg `-0.0042` n `170`; fx avg `0.0071` n `6`; index avg `-0.0007` n `27`; metal avg `-0.0026` n `21`; unknown avg `0.4917` n `1258`
- 24h: commodity avg `-0.1654` n `13`; crypto_alt avg `3.7677` n `240`; crypto_major avg `5.3035` n `8`; equity avg `2.4549` n `170`; fx avg `0.0215` n `6`; index avg `0.2076` n `27`; metal avg `0.2912` n `21`; unknown avg `3.9233` n `953`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0759`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0725`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0667`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal

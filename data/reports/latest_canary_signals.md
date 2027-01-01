# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T20:07:27.020241+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0483` n `13`; crypto_alt avg `0.0365` n `240`; crypto_major avg `0.0045` n `8`; equity avg `0.0065` n `212`; fx avg `0.002` n `6`; index avg `0.001` n `27`; metal avg `-0.0052` n `21`; unknown avg `1.912` n `1461`
- 1h: commodity avg `0.1057` n `13`; crypto_alt avg `0.2125` n `240`; crypto_major avg `0.1779` n `8`; equity avg `-0.0237` n `212`; fx avg `-0.0006` n `6`; index avg `0.0006` n `27`; metal avg `-0.039` n `21`; unknown avg `2.8415` n `1463`
- 4h: commodity avg `0.303` n `13`; crypto_alt avg `0.0359` n `240`; crypto_major avg `0.1443` n `8`; equity avg `-0.0631` n `212`; fx avg `0.0037` n `6`; index avg `0.0113` n `27`; metal avg `-0.0121` n `21`; unknown avg `10.4202` n `1413`
- 24h: commodity avg `0.1634` n `13`; crypto_alt avg `1.9917` n `240`; crypto_major avg `1.2109` n `8`; equity avg `0.2425` n `212`; fx avg `0.0399` n `6`; index avg `0.0382` n `27`; metal avg `-0.0733` n `21`; unknown avg `0.1039` n `1054`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1442`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.142`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1419`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1318`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1249`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1247`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1215`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1161`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0923`, n `668`, weak_sample_signal

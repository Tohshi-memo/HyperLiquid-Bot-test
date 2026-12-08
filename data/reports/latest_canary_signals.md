# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T13:37:26.152381+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1324` n `13`; crypto_alt avg `-0.0447` n `240`; crypto_major avg `-0.0067` n `8`; equity avg `-0.1878` n `169`; fx avg `0.0084` n `6`; index avg `-0.0204` n `27`; metal avg `0.0819` n `21`; unknown avg `4.2435` n `1272`
- 1h: commodity avg `0.2233` n `13`; crypto_alt avg `-0.3804` n `240`; crypto_major avg `-0.669` n `8`; equity avg `-0.4495` n `169`; fx avg `0.0127` n `6`; index avg `-0.048` n `27`; metal avg `0.0602` n `21`; unknown avg `3.5374` n `1258`
- 4h: commodity avg `0.2133` n `13`; crypto_alt avg `-0.5365` n `240`; crypto_major avg `-0.5337` n `8`; equity avg `-0.8065` n `169`; fx avg `-0.02` n `6`; index avg `-0.0637` n `27`; metal avg `-0.2221` n `21`; unknown avg `0.7979` n `1242`
- 24h: commodity avg `-0.24` n `13`; crypto_alt avg `1.8556` n `240`; crypto_major avg `-0.2099` n `8`; equity avg `3.9735` n `169`; fx avg `0.0621` n `6`; index avg `0.1001` n `27`; metal avg `-0.101` n `21`; unknown avg `9.7276` n `1136`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1208`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1089`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.097`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0851`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal

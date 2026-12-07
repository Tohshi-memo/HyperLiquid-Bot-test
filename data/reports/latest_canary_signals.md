# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T10:52:36.878094+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0103` n `13`; crypto_alt avg `0.0501` n `240`; crypto_major avg `0.1438` n `8`; equity avg `0.1356` n `169`; fx avg `0.013` n `6`; index avg `0.0188` n `27`; metal avg `-0.0012` n `21`; unknown avg `0.0061` n `1270`
- 1h: commodity avg `-0.0605` n `13`; crypto_alt avg `-0.6184` n `240`; crypto_major avg `-0.7244` n `8`; equity avg `-0.4941` n `169`; fx avg `0.0188` n `6`; index avg `-0.0384` n `27`; metal avg `-0.0744` n `21`; unknown avg `0.0658` n `1254`
- 4h: commodity avg `-0.2355` n `13`; crypto_alt avg `-0.2649` n `240`; crypto_major avg `-0.1672` n `8`; equity avg `-0.1863` n `169`; fx avg `0.0169` n `6`; index avg `0.014` n `27`; metal avg `-0.0502` n `21`; unknown avg `186.9536` n `1076`
- 24h: commodity avg `-0.0034` n `13`; crypto_alt avg `3.1023` n `240`; crypto_major avg `4.0256` n `8`; equity avg `-0.63` n `169`; fx avg `-0.0653` n `6`; index avg `0.0337` n `27`; metal avg `-0.052` n `21`; unknown avg `1.7246` n `1027`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1552`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1233`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1202`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1073`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1039`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0936`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0848`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal

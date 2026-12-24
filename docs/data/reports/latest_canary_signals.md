# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T12:52:48.262215+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0005` n `13`; crypto_alt avg `-0.1362` n `240`; crypto_major avg `-0.0339` n `8`; equity avg `-0.0886` n `198`; fx avg `-0.0042` n `6`; index avg `-0.0052` n `27`; metal avg `-0.0001` n `21`; unknown avg `-0.0356` n `1368`
- 1h: commodity avg `-0.132` n `13`; crypto_alt avg `-0.044` n `240`; crypto_major avg `0.0734` n `8`; equity avg `-0.3264` n `198`; fx avg `0.0116` n `6`; index avg `-0.0291` n `27`; metal avg `-0.0751` n `21`; unknown avg `0.7657` n `1340`
- 4h: commodity avg `-0.0324` n `13`; crypto_alt avg `0.2838` n `240`; crypto_major avg `-0.0216` n `8`; equity avg `0.001` n `198`; fx avg `0.0356` n `6`; index avg `0.011` n `27`; metal avg `-0.1553` n `21`; unknown avg `0.8001` n `1332`
- 24h: commodity avg `-0.5682` n `13`; crypto_alt avg `1.9841` n `240`; crypto_major avg `2.1935` n `8`; equity avg `1.9821` n `197`; fx avg `0.0121` n `6`; index avg `0.1186` n `27`; metal avg `0.5069` n `21`; unknown avg `24.3041` n `1075`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1258`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1253`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1032`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0973`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0726`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0726`, n `668`, weak_sample_signal

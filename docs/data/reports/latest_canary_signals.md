# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T15:07:31.966070+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0008` n `13`; crypto_alt avg `0.1105` n `240`; crypto_major avg `-0.0505` n `8`; equity avg `0.0056` n `198`; fx avg `0.0026` n `6`; index avg `0.0003` n `27`; metal avg `0.0035` n `21`; unknown avg `1.1694` n `1356`
- 1h: commodity avg `0.0052` n `13`; crypto_alt avg `0.0711` n `240`; crypto_major avg `-0.0968` n `8`; equity avg `0.0009` n `198`; fx avg `0.0051` n `6`; index avg `-0.0013` n `27`; metal avg `0.0057` n `21`; unknown avg `-0.6225` n `1358`
- 4h: commodity avg `-0.0068` n `13`; crypto_alt avg `0.0256` n `240`; crypto_major avg `-0.0513` n `8`; equity avg `-0.0107` n `198`; fx avg `0.0123` n `6`; index avg `-0.0049` n `27`; metal avg `0.0145` n `21`; unknown avg `3.0481` n `1346`
- 24h: commodity avg `-0.16` n `13`; crypto_alt avg `0.1471` n `240`; crypto_major avg `-0.2015` n `8`; equity avg `0.0975` n `198`; fx avg `0.0534` n `6`; index avg `0.0122` n `27`; metal avg `0.0211` n `21`; unknown avg `163.6284` n `1048`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1165`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0772`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0735`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T20:52:36.942009+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.27` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0097` n `13`; crypto_alt avg `-0.2229` n `240`; crypto_major avg `-0.174` n `8`; equity avg `-0.3495` n `212`; fx avg `0.0007` n `6`; index avg `-0.0243` n `27`; metal avg `-0.0583` n `21`; unknown avg `0.9231` n `1504`
- 1h: commodity avg `-0.0557` n `13`; crypto_alt avg `-0.1797` n `240`; crypto_major avg `-0.2834` n `8`; equity avg `0.0985` n `212`; fx avg `0.0038` n `6`; index avg `0.0139` n `27`; metal avg `-0.0579` n `21`; unknown avg `15.7153` n `1456`
- 4h: commodity avg `0.1211` n `13`; crypto_alt avg `-0.0614` n `240`; crypto_major avg `0.2039` n `8`; equity avg `0.1226` n `212`; fx avg `-0.0005` n `6`; index avg `-0.0146` n `27`; metal avg `-0.0618` n `21`; unknown avg `10.3347` n `1454`
- 24h: commodity avg `0.9735` n `13`; crypto_alt avg `0.4603` n `240`; crypto_major avg `1.8449` n `8`; equity avg `-1.2126` n `212`; fx avg `-0.1176` n `6`; index avg `-0.1588` n `27`; metal avg `1.2889` n `21`; unknown avg `2.7804` n `1107`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1542`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.147`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1433`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1409`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.132`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1193`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1122`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1118`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1091`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1015`, n `668`, weak_sample_signal

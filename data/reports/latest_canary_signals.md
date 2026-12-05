# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T08:52:26.034008+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.06` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0072` n `13`; crypto_alt avg `-0.1343` n `240`; crypto_major avg `-0.0918` n `8`; equity avg `-0.0056` n `169`; fx avg `-0.006` n `6`; index avg `-0.0032` n `27`; metal avg `-0.0029` n `21`; unknown avg `0.001` n `1269`
- 1h: commodity avg `-0.011` n `13`; crypto_alt avg `0.3205` n `240`; crypto_major avg `0.3515` n `8`; equity avg `0.1027` n `169`; fx avg `-0.0111` n `6`; index avg `0.0118` n `27`; metal avg `0.0101` n `21`; unknown avg `0.1972` n `1217`
- 4h: commodity avg `0.0914` n `13`; crypto_alt avg `0.3876` n `240`; crypto_major avg `1.0007` n `8`; equity avg `0.2418` n `169`; fx avg `-0.0024` n `6`; index avg `0.0234` n `27`; metal avg `-0.0179` n `21`; unknown avg `3.1983` n `1198`
- 24h: commodity avg `-0.5073` n `13`; crypto_alt avg `-9.249` n `240`; crypto_major avg `-8.5846` n `8`; equity avg `-0.6102` n `169`; fx avg `-0.0276` n `6`; index avg `-0.0664` n `27`; metal avg `1.09` n `21`; unknown avg `24.0022` n `1057`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1048`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1024`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1007`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal

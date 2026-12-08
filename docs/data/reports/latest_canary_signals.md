# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T11:22:27.193598+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `1.5539` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0402` n `13`; crypto_alt avg `0.1568` n `240`; crypto_major avg `0.2852` n `8`; equity avg `0.1065` n `169`; fx avg `-0.0071` n `6`; index avg `0.0103` n `27`; metal avg `0.0194` n `21`; unknown avg `0.0982` n `1268`
- 1h: commodity avg `0.0671` n `13`; crypto_alt avg `0.2437` n `240`; crypto_major avg `0.566` n `8`; equity avg `0.1163` n `169`; fx avg `0.0074` n `6`; index avg `0.0039` n `27`; metal avg `-0.036` n `21`; unknown avg `40.3862` n `1256`
- 4h: commodity avg `0.3999` n `13`; crypto_alt avg `1.0201` n `240`; crypto_major avg `1.1534` n `8`; equity avg `-0.4005` n `169`; fx avg `0.0008` n `6`; index avg `-0.0356` n `27`; metal avg `-0.1673` n `21`; unknown avg `43.1473` n `1200`
- 24h: commodity avg `-0.4744` n `13`; crypto_alt avg `1.6677` n `240`; crypto_major avg `-1.0228` n `8`; equity avg `3.2143` n `169`; fx avg `0.1067` n `6`; index avg `0.0255` n `27`; metal avg `-0.1258` n `21`; unknown avg `11.8232` n `1130`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1203`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1072`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.102`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1016`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1015`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1007`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T09:52:28.145906+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.5` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.0095` n `13`; crypto_alt avg `-0.006` n `240`; crypto_major avg `-0.0498` n `8`; equity avg `-0.0434` n `169`; fx avg `0.001` n `6`; index avg `-0.0026` n `27`; metal avg `-0.0016` n `21`; unknown avg `0.0059` n `1278`
- 1h: commodity avg `0.0023` n `13`; crypto_alt avg `-0.1062` n `240`; crypto_major avg `-0.2076` n `8`; equity avg `-0.0957` n `169`; fx avg `-0.001` n `6`; index avg `-0.0022` n `27`; metal avg `-0.001` n `21`; unknown avg `0.007` n `1264`
- 4h: commodity avg `-0.0127` n `13`; crypto_alt avg `-0.3595` n `240`; crypto_major avg `-0.3315` n `8`; equity avg `0.0113` n `169`; fx avg `-0.0073` n `6`; index avg `0.019` n `27`; metal avg `-0.0064` n `21`; unknown avg `0.092` n `1198`
- 24h: commodity avg `0.1674` n `13`; crypto_alt avg `0.7858` n `240`; crypto_major avg `1.205` n `8`; equity avg `0.5911` n `169`; fx avg `0.008` n `6`; index avg `0.0428` n `27`; metal avg `0.0576` n `21`; unknown avg `112.3128` n `1087`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1515`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1423`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1042`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1039`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1031`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1012`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0982`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0843`, n `668`, weak_sample_signal

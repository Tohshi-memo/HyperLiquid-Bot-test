# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T10:07:36.170214+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.048` n `13`; crypto_alt avg `0.0742` n `240`; crypto_major avg `0.0989` n `8`; equity avg `-0.0432` n `206`; fx avg `-0.0021` n `6`; index avg `-0.0091` n `27`; metal avg `0.0051` n `21`; unknown avg `0.4051` n `1480`
- 1h: commodity avg `-0.1443` n `13`; crypto_alt avg `-0.0953` n `240`; crypto_major avg `-0.2343` n `8`; equity avg `0.0099` n `206`; fx avg `0.0072` n `6`; index avg `0.0041` n `27`; metal avg `-0.0905` n `21`; unknown avg `6.3572` n `1486`
- 4h: commodity avg `-0.257` n `13`; crypto_alt avg `0.5814` n `240`; crypto_major avg `-0.2351` n `8`; equity avg `-0.1225` n `206`; fx avg `-0.0744` n `6`; index avg `-0.0421` n `27`; metal avg `-0.2241` n `21`; unknown avg `115.5408` n `1428`
- 24h: commodity avg `-1.1137` n `13`; crypto_alt avg `1.4201` n `240`; crypto_major avg `-0.5734` n `8`; equity avg `-0.9409` n `206`; fx avg `-0.1912` n `6`; index avg `-0.0588` n `27`; metal avg `-0.8629` n `21`; unknown avg `2.1491` n `1069`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1696`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1591`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.128`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1215`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1193`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0921`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0884`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0884`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal

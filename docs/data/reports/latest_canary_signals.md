# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T10:52:31.283409+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0242` n `13`; crypto_alt avg `0.2069` n `240`; crypto_major avg `0.3776` n `8`; equity avg `0.0772` n `206`; fx avg `-0.0019` n `6`; index avg `0.0062` n `27`; metal avg `-0.0298` n `21`; unknown avg `1.961` n `1504`
- 1h: commodity avg `-0.0506` n `13`; crypto_alt avg `0.1394` n `240`; crypto_major avg `0.2358` n `8`; equity avg `-0.0182` n `206`; fx avg `0.0071` n `6`; index avg `-0.0044` n `27`; metal avg `-0.0454` n `21`; unknown avg `0.5132` n `1482`
- 4h: commodity avg `-0.2396` n `13`; crypto_alt avg `0.9645` n `240`; crypto_major avg `0.1972` n `8`; equity avg `-0.0118` n `206`; fx avg `-0.0392` n `6`; index avg `-0.0233` n `27`; metal avg `-0.2717` n `21`; unknown avg `1.3404` n `1430`
- 24h: commodity avg `-1.0264` n `13`; crypto_alt avg `1.8933` n `240`; crypto_major avg `0.1467` n `8`; equity avg `-0.88` n `206`; fx avg `-0.2117` n `6`; index avg `-0.0629` n `27`; metal avg `-0.7345` n `21`; unknown avg `1.1872` n `1069`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1697`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1591`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1267`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1202`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1191`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0913`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0835`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal

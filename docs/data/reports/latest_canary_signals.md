# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T09:22:43.535674+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0254` n `13`; crypto_alt avg `-0.1748` n `240`; crypto_major avg `-0.3089` n `8`; equity avg `0.0235` n `206`; fx avg `0.0074` n `6`; index avg `0.0032` n `27`; metal avg `-0.0649` n `21`; unknown avg `0.4423` n `1508`
- 1h: commodity avg `-0.0387` n `13`; crypto_alt avg `0.1746` n `240`; crypto_major avg `-0.0904` n `8`; equity avg `0.1651` n `206`; fx avg `-0.0102` n `6`; index avg `0.0139` n `27`; metal avg `-0.0814` n `21`; unknown avg `-0.0181` n `1484`
- 4h: commodity avg `-0.3833` n `13`; crypto_alt avg `0.328` n `240`; crypto_major avg `-0.3471` n `8`; equity avg `-0.1947` n `206`; fx avg `-0.0752` n `6`; index avg `-0.0495` n `27`; metal avg `-0.1437` n `21`; unknown avg `115.4147` n `1404`
- 24h: commodity avg `-0.9641` n `13`; crypto_alt avg `1.3287` n `240`; crypto_major avg `-0.8208` n `8`; equity avg `-1.0813` n `206`; fx avg `-0.2093` n `6`; index avg `-0.071` n `27`; metal avg `-0.8173` n `21`; unknown avg `1.1089` n `1071`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1701`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1593`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1318`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1244`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1189`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0929`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T12:37:36.151261+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0877` n `13`; crypto_alt avg `-0.0915` n `240`; crypto_major avg `0.0416` n `8`; equity avg `0.0078` n `206`; fx avg `0.0127` n `6`; index avg `0.0042` n `27`; metal avg `-0.0428` n `21`; unknown avg `-0.1626` n `1504`
- 1h: commodity avg `0.2656` n `13`; crypto_alt avg `-0.204` n `240`; crypto_major avg `-0.3312` n `8`; equity avg `0.1331` n `206`; fx avg `0.0257` n `6`; index avg `0.0312` n `27`; metal avg `-0.0906` n `21`; unknown avg `2.0931` n `1466`
- 4h: commodity avg `0.1054` n `13`; crypto_alt avg `0.2809` n `240`; crypto_major avg `-0.0325` n `8`; equity avg `0.3843` n `206`; fx avg `0.0268` n `6`; index avg `0.0551` n `27`; metal avg `-0.3043` n `21`; unknown avg `1.3989` n `1462`
- 24h: commodity avg `-0.6261` n `13`; crypto_alt avg `1.6513` n `240`; crypto_major avg `0.2232` n `8`; equity avg `-0.5065` n `206`; fx avg `-0.2025` n `6`; index avg `-0.0072` n `27`; metal avg `-0.8274` n `21`; unknown avg `1.2645` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1691`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1585`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1266`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1191`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.118`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal

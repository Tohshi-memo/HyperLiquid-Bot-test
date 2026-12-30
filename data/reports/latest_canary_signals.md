# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T10:36:14.731455+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0048` n `13`; crypto_alt avg `-0.0426` n `240`; crypto_major avg `-0.19` n `8`; equity avg `0.028` n `206`; fx avg `-0.0028` n `6`; index avg `0.0056` n `27`; metal avg `-0.0087` n `21`; unknown avg `0.5384` n `1506`
- 1h: commodity avg `-0.0733` n `13`; crypto_alt avg `-0.018` n `240`; crypto_major avg `-0.1666` n `8`; equity avg `-0.0588` n `206`; fx avg `0.0024` n `6`; index avg `0.0004` n `27`; metal avg `-0.0443` n `21`; unknown avg `2.3989` n `1482`
- 4h: commodity avg `-0.1314` n `13`; crypto_alt avg `0.7593` n `240`; crypto_major avg `-0.2331` n `8`; equity avg `-0.0797` n `206`; fx avg `-0.042` n `6`; index avg `-0.037` n `27`; metal avg `-0.25` n `21`; unknown avg `2.6537` n `1432`
- 24h: commodity avg `-1.0169` n `13`; crypto_alt avg `1.2464` n `240`; crypto_major avg `-0.6356` n `8`; equity avg `-0.9426` n `206`; fx avg `-0.1966` n `6`; index avg `-0.0632` n `27`; metal avg `-0.6775` n `21`; unknown avg `1.2091` n `1069`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1695`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.159`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1271`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1206`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1191`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T10:07:43.954030+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0016` n `13`; crypto_alt avg `-0.0108` n `240`; crypto_major avg `-0.0367` n `8`; equity avg `-0.0184` n `198`; fx avg `-0.007` n `6`; index avg `-0.0008` n `27`; metal avg `0.0048` n `21`; unknown avg `0.0337` n `1354`
- 1h: commodity avg `-0.0176` n `13`; crypto_alt avg `0.308` n `240`; crypto_major avg `0.2537` n `8`; equity avg `-0.0183` n `198`; fx avg `-0.0111` n `6`; index avg `-0.0009` n `27`; metal avg `0.01` n `21`; unknown avg `0.1965` n `1352`
- 4h: commodity avg `-0.0097` n `13`; crypto_alt avg `0.527` n `240`; crypto_major avg `0.4424` n `8`; equity avg `-0.1547` n `198`; fx avg `0.0006` n `6`; index avg `-0.0302` n `27`; metal avg `0.0201` n `21`; unknown avg `18.1609` n `1296`
- 24h: commodity avg `-0.3231` n `13`; crypto_alt avg `1.5102` n `240`; crypto_major avg `1.9322` n `8`; equity avg `0.0462` n `198`; fx avg `0.0394` n `6`; index avg `-0.0325` n `27`; metal avg `-0.0271` n `21`; unknown avg `0.1025` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1377`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0971`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0779`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0698`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0642`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0635`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0594`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T23:52:27.414861+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0244` n `13`; crypto_alt avg `0.031` n `240`; crypto_major avg `0.1108` n `8`; equity avg `-0.046` n `212`; fx avg `-0.0026` n `6`; index avg `-0.0045` n `27`; metal avg `-0.015` n `21`; unknown avg `0.5203` n `1503`
- 1h: commodity avg `0.1423` n `13`; crypto_alt avg `-0.3428` n `240`; crypto_major avg `-0.5112` n `8`; equity avg `-0.0994` n `212`; fx avg `0.0023` n `6`; index avg `-0.008` n `27`; metal avg `-0.0354` n `21`; unknown avg `3.6036` n `1478`
- 4h: commodity avg `0.0758` n `13`; crypto_alt avg `0.3687` n `240`; crypto_major avg `0.0427` n `8`; equity avg `0.1987` n `212`; fx avg `0.0085` n `6`; index avg `0.0266` n `27`; metal avg `-0.0554` n `21`; unknown avg `-0.1142` n `1200`
- 24h: commodity avg `0.9891` n `13`; crypto_alt avg `-0.6793` n `240`; crypto_major avg `0.0719` n `8`; equity avg `-1.1085` n `212`; fx avg `-0.1204` n `6`; index avg `-0.1148` n `27`; metal avg `1.3322` n `21`; unknown avg `1.1949` n `1125`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1401`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.136`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1347`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1285`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1256`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1111`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1081`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0929`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal

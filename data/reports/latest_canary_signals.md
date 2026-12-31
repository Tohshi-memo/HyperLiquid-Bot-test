# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T11:07:31.663425+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0122` n `13`; crypto_alt avg `-0.0881` n `240`; crypto_major avg `0.0705` n `8`; equity avg `0.1083` n `209`; fx avg `-0.0311` n `6`; index avg `0.0159` n `27`; metal avg `0.0595` n `21`; unknown avg `4.1003` n `1483`
- 1h: commodity avg `0.0915` n `13`; crypto_alt avg `-0.1458` n `240`; crypto_major avg `0.2002` n `8`; equity avg `0.0037` n `209`; fx avg `-0.0466` n `6`; index avg `0.004` n `27`; metal avg `-0.1184` n `21`; unknown avg `4.5999` n `1483`
- 4h: commodity avg `0.3308` n `13`; crypto_alt avg `-0.1626` n `240`; crypto_major avg `-0.0441` n `8`; equity avg `-0.0014` n `209`; fx avg `0.0519` n `6`; index avg `0.0059` n `27`; metal avg `-0.1928` n `21`; unknown avg `6.6208` n `1421`
- 24h: commodity avg `0.9493` n `13`; crypto_alt avg `1.654` n `240`; crypto_major avg `3.0117` n `8`; equity avg `-1.1418` n `209`; fx avg `-0.0644` n `6`; index avg `-0.1607` n `27`; metal avg `0.9946` n `21`; unknown avg `16.1574` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1638`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1629`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1388`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1364`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1186`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1168`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0958`, n `668`, weak_sample_signal

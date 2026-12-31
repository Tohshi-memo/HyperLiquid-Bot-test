# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T15:07:36.671661+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.09` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.1354` n `13`; crypto_alt avg `0.0664` n `240`; crypto_major avg `0.0832` n `8`; equity avg `0.353` n `209`; fx avg `0.0117` n `6`; index avg `0.0403` n `27`; metal avg `0.1319` n `21`; unknown avg `1.1724` n `1477`
- 1h: commodity avg `0.3476` n `13`; crypto_alt avg `-1.0628` n `240`; crypto_major avg `-0.853` n `8`; equity avg `-0.0718` n `209`; fx avg `-0.0156` n `6`; index avg `0.0161` n `27`; metal avg `0.2371` n `21`; unknown avg `2.6589` n `1479`
- 4h: commodity avg `-0.0315` n `13`; crypto_alt avg `-0.8034` n `240`; crypto_major avg `-0.371` n `8`; equity avg `-0.2976` n `209`; fx avg `-0.0357` n `6`; index avg `0.008` n `27`; metal avg `0.5941` n `21`; unknown avg `3.3652` n `1463`
- 24h: commodity avg `0.9427` n `13`; crypto_alt avg `0.3151` n `240`; crypto_major avg `2.2348` n `8`; equity avg `-1.3429` n `209`; fx avg `-0.1202` n `6`; index avg `-0.1278` n `27`; metal avg `1.4051` n `21`; unknown avg `16.6867` n `1089`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1544`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1541`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1354`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1337`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1318`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.113`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1078`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1048`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1048`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0995`, n `668`, weak_sample_signal

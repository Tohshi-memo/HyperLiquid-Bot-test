# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T02:59:00.640408+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1151` n `13`; crypto_alt avg `0.2357` n `240`; crypto_major avg `0.3247` n `8`; equity avg `-0.0726` n `206`; fx avg `0.0042` n `6`; index avg `-0.0127` n `27`; metal avg `0.0427` n `21`; unknown avg `2.604` n `1508`
- 1h: commodity avg `0.0606` n `13`; crypto_alt avg `0.0923` n `240`; crypto_major avg `-0.058` n `8`; equity avg `-0.2012` n `206`; fx avg `-0.002` n `6`; index avg `-0.021` n `27`; metal avg `0.0071` n `21`; unknown avg `169.8875` n `1482`
- 4h: commodity avg `-0.0365` n `13`; crypto_alt avg `0.1625` n `240`; crypto_major avg `0.1082` n `8`; equity avg `0.2468` n `206`; fx avg `0.0515` n `6`; index avg `0.0412` n `27`; metal avg `0.022` n `21`; unknown avg `1.5288` n `1444`
- 24h: commodity avg `-0.5009` n `13`; crypto_alt avg `-0.4639` n `240`; crypto_major avg `-1.9285` n `8`; equity avg `-1.3387` n `206`; fx avg `-0.0938` n `6`; index avg `-0.0925` n `27`; metal avg `-0.4122` n `21`; unknown avg `2.6472` n `1094`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1479`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1358`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1292`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1199`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1034`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0927`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T10:37:26.340612+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0599` n `13`; crypto_alt avg `-0.147` n `240`; crypto_major avg `-0.1156` n `8`; equity avg `-0.0237` n `209`; fx avg `-0.0039` n `6`; index avg `0.0046` n `27`; metal avg `-0.0416` n `21`; unknown avg `0.0745` n `1505`
- 1h: commodity avg `0.1347` n `13`; crypto_alt avg `-0.0025` n `240`; crypto_major avg `-0.0062` n `8`; equity avg `0.1106` n `209`; fx avg `0.0054` n `6`; index avg `0.0147` n `27`; metal avg `-0.1561` n `21`; unknown avg `0.0208` n `1483`
- 4h: commodity avg `0.4062` n `13`; crypto_alt avg `-0.6202` n `240`; crypto_major avg `-0.9016` n `8`; equity avg `-0.273` n `209`; fx avg `0.0984` n `6`; index avg `-0.0227` n `27`; metal avg `-0.1707` n `21`; unknown avg `0.9563` n `1410`
- 24h: commodity avg `0.9366` n `13`; crypto_alt avg `1.9088` n `240`; crypto_major avg `2.9856` n `8`; equity avg `-0.9596` n `209`; fx avg `-0.024` n `6`; index avg `-0.1683` n `27`; metal avg `0.8599` n `21`; unknown avg `15.7932` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1643`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1634`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.139`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1367`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1195`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1169`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0966`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0966`, n `668`, weak_sample_signal

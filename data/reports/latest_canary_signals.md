# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T22:22:32.201064+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0064` n `13`; crypto_alt avg `-0.1093` n `240`; crypto_major avg `-0.2949` n `8`; equity avg `-0.0201` n `206`; fx avg `-0.0086` n `6`; index avg `-0.0023` n `27`; metal avg `-0.0048` n `21`; unknown avg `0.8419` n `1371`
- 1h: commodity avg `0.007` n `13`; crypto_alt avg `0.1016` n `240`; crypto_major avg `-0.1658` n `8`; equity avg `0.0021` n `206`; fx avg `0.0004` n `6`; index avg `0.0006` n `27`; metal avg `-0.0031` n `21`; unknown avg `41.9227` n `1343`
- 4h: commodity avg `-0.0063` n `13`; crypto_alt avg `-0.1703` n `240`; crypto_major avg `-0.6332` n `8`; equity avg `0.2077` n `206`; fx avg `-0.0142` n `6`; index avg `0.0041` n `27`; metal avg `-0.0054` n `21`; unknown avg `2.5263` n `1231`
- 24h: commodity avg `-0.1346` n `13`; crypto_alt avg `-1.0767` n `240`; crypto_major avg `-1.7591` n `8`; equity avg `0.0406` n `203`; fx avg `0.0316` n `6`; index avg `-0.0139` n `27`; metal avg `-0.0351` n `21`; unknown avg `111.5296` n `1041`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.116`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0775`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal

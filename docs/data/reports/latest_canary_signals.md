# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T22:26:34.734182+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0044` n `13`; crypto_alt avg `-0.2482` n `240`; crypto_major avg `-0.4575` n `8`; equity avg `-0.0471` n `206`; fx avg `-0.0086` n `6`; index avg `-0.0043` n `27`; metal avg `-0.0114` n `21`; unknown avg `1.6404` n `1371`
- 1h: commodity avg `0.0089` n `13`; crypto_alt avg `-0.0378` n `240`; crypto_major avg `-0.3285` n `8`; equity avg `-0.025` n `206`; fx avg `0.0004` n `6`; index avg `-0.0014` n `27`; metal avg `-0.0097` n `21`; unknown avg `42.5087` n `1343`
- 4h: commodity avg `-0.0044` n `13`; crypto_alt avg `-0.3091` n `240`; crypto_major avg `-0.795` n `8`; equity avg `0.1806` n `206`; fx avg `-0.0142` n `6`; index avg `0.002` n `27`; metal avg `-0.012` n `21`; unknown avg `2.5873` n `1231`
- 24h: commodity avg `-0.1326` n `13`; crypto_alt avg `-1.2148` n `240`; crypto_major avg `-1.9188` n `8`; equity avg `0.015` n `203`; fx avg `0.0316` n `6`; index avg `-0.0159` n `27`; metal avg `-0.0417` n `21`; unknown avg `111.494` n `1041`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.116`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal

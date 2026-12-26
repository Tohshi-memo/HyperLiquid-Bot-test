# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T21:22:43.464656+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0127` n `13`; crypto_alt avg `-0.2027` n `240`; crypto_major avg `-0.2279` n `8`; equity avg `-0.0221` n `206`; fx avg `0.0001` n `6`; index avg `-0.0019` n `27`; metal avg `-0.0013` n `21`; unknown avg `2.9589` n `1371`
- 1h: commodity avg `-0.0499` n `13`; crypto_alt avg `-0.3276` n `240`; crypto_major avg `-0.154` n `8`; equity avg `-0.0329` n `206`; fx avg `-0.0019` n `6`; index avg `-0.0037` n `27`; metal avg `0.0036` n `21`; unknown avg `0.0292` n `1261`
- 4h: commodity avg `0.0008` n `13`; crypto_alt avg `-0.3119` n `240`; crypto_major avg `-0.2911` n `8`; equity avg `0.1028` n `206`; fx avg `-0.0136` n `6`; index avg `0.0022` n `27`; metal avg `-0.0071` n `21`; unknown avg `3.9838` n `1209`
- 24h: commodity avg `-0.1155` n `13`; crypto_alt avg `-0.6918` n `240`; crypto_major avg `-0.5765` n `8`; equity avg `0.0297` n `203`; fx avg `0.0321` n `6`; index avg `-0.0089` n `27`; metal avg `-0.0165` n `21`; unknown avg `111.1846` n `1043`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.117`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.097`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0958`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal

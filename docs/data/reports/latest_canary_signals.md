# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T07:37:52.793906+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.004` n `13`; crypto_alt avg `-0.0802` n `240`; crypto_major avg `-0.3567` n `8`; equity avg `-0.1007` n `198`; fx avg `-0.0027` n `6`; index avg `-0.0097` n `27`; metal avg `-0.0037` n `21`; unknown avg `16.7191` n `1368`
- 1h: commodity avg `0.0438` n `13`; crypto_alt avg `-0.0923` n `240`; crypto_major avg `-0.3833` n `8`; equity avg `-0.169` n `198`; fx avg `-0.0049` n `6`; index avg `-0.0242` n `27`; metal avg `-0.0` n `21`; unknown avg `392.8838` n `1352`
- 4h: commodity avg `0.0319` n `13`; crypto_alt avg `0.3194` n `240`; crypto_major avg `0.3774` n `8`; equity avg `-0.1137` n `198`; fx avg `0.0064` n `6`; index avg `-0.0298` n `27`; metal avg `0.018` n `21`; unknown avg `17.3658` n `1312`
- 24h: commodity avg `-0.3744` n `13`; crypto_alt avg `1.6773` n `240`; crypto_major avg `1.7491` n `8`; equity avg `0.3221` n `198`; fx avg `0.0258` n `6`; index avg `-0.0258` n `27`; metal avg `-0.0783` n `21`; unknown avg `181.8241` n `1130`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1287`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1068`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0935`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0767`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.076`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0635`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0631`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0625`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T09:52:31.267042+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0441` n `13`; crypto_alt avg `-0.051` n `239`; crypto_major avg `-0.0194` n `8`; equity avg `0.0258` n `168`; fx avg `-0.0155` n `6`; index avg `-0.0043` n `27`; metal avg `-0.0373` n `21`; unknown avg `-0.2643` n `1265`
- 1h: commodity avg `0.0767` n `13`; crypto_alt avg `-0.2559` n `239`; crypto_major avg `-0.2376` n `8`; equity avg `-0.3106` n `168`; fx avg `0.0171` n `6`; index avg `-0.0416` n `27`; metal avg `-0.0448` n `21`; unknown avg `1.5923` n `1257`
- 4h: commodity avg `-0.0265` n `13`; crypto_alt avg `-0.3905` n `239`; crypto_major avg `-0.7405` n `8`; equity avg `-0.1492` n `168`; fx avg `0.0177` n `6`; index avg `-0.0024` n `27`; metal avg `-0.1543` n `21`; unknown avg `2.0102` n `1183`
- 24h: commodity avg `0.1987` n `13`; crypto_alt avg `1.8394` n `239`; crypto_major avg `2.5683` n `8`; equity avg `2.4175` n `168`; fx avg `-0.1121` n `6`; index avg `0.3398` n `27`; metal avg `-0.0465` n `20`; unknown avg `229.7194` n `972`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1432`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1363`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1171`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1149`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0659`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0656`, n `668`, weak_sample_signal

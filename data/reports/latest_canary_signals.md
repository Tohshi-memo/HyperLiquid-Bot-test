# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T15:52:41.389653+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0012` n `13`; crypto_alt avg `0.0819` n `239`; crypto_major avg `0.2003` n `8`; equity avg `0.1257` n `168`; fx avg `-0.0036` n `6`; index avg `0.0067` n `27`; metal avg `0.0191` n `21`; unknown avg `1.5024` n `1267`
- 1h: commodity avg `0.0915` n `13`; crypto_alt avg `-0.1353` n `239`; crypto_major avg `0.2156` n `8`; equity avg `-0.2151` n `168`; fx avg `-0.0208` n `6`; index avg `0.0184` n `27`; metal avg `0.0793` n `21`; unknown avg `1.5191` n `1257`
- 4h: commodity avg `0.0348` n `13`; crypto_alt avg `-0.8743` n `239`; crypto_major avg `-0.815` n `8`; equity avg `0.5318` n `168`; fx avg `-0.1102` n `6`; index avg `0.0278` n `27`; metal avg `-0.2061` n `21`; unknown avg `7.187` n `1249`
- 24h: commodity avg `0.1555` n `13`; crypto_alt avg `-0.9082` n `239`; crypto_major avg `-1.0028` n `8`; equity avg `1.565` n `168`; fx avg `-0.2657` n `6`; index avg `0.2144` n `27`; metal avg `-0.3665` n `20`; unknown avg `11.178` n `1025`

## Correlations

- risk_on_score -> commodity_forward_1h_return_pct: corr `0.1248`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1183`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1132`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1064`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1026`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0711`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0702`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T00:52:29.990280+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0436` n `13`; crypto_alt avg `0.0615` n `239`; crypto_major avg `0.1124` n `8`; equity avg `0.2189` n `168`; fx avg `-0.0009` n `6`; index avg `0.0339` n `27`; metal avg `0.0028` n `21`; unknown avg `2.2432` n `1265`
- 1h: commodity avg `-0.0281` n `13`; crypto_alt avg `-0.0193` n `239`; crypto_major avg `0.1812` n `8`; equity avg `0.5064` n `168`; fx avg `0.0252` n `6`; index avg `0.0765` n `27`; metal avg `-0.0523` n `21`; unknown avg `362.983` n `1247`
- 4h: commodity avg `-0.1964` n `13`; crypto_alt avg `-0.5702` n `239`; crypto_major avg `-0.1844` n `8`; equity avg `0.0965` n `168`; fx avg `0.0395` n `6`; index avg `0.0462` n `27`; metal avg `0.006` n `21`; unknown avg `617.501` n `1137`
- 24h: commodity avg `-0.3069` n `13`; crypto_alt avg `0.5253` n `239`; crypto_major avg `1.6504` n `8`; equity avg `1.9729` n `168`; fx avg `0.0498` n `6`; index avg `0.2434` n `27`; metal avg `0.0844` n `20`; unknown avg `180.4031` n `986`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1518`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1473`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1233`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.123`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0937`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0675`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0671`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0539`, n `668`, weak_sample_signal

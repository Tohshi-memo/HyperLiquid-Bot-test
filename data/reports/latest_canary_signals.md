# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T23:52:27.750500+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.035` n `13`; crypto_alt avg `0.5279` n `239`; crypto_major avg `0.5685` n `8`; equity avg `0.1269` n `168`; fx avg `0.0117` n `6`; index avg `-0.0035` n `27`; metal avg `-0.0411` n `21`; unknown avg `201.3152` n `1253`
- 1h: commodity avg `-0.19` n `13`; crypto_alt avg `1.1802` n `239`; crypto_major avg `1.4992` n `8`; equity avg `0.5982` n `168`; fx avg `-0.0113` n `6`; index avg `0.0483` n `27`; metal avg `0.1998` n `21`; unknown avg `371.2132` n `1219`
- 4h: commodity avg `-0.1952` n `13`; crypto_alt avg `-0.8527` n `239`; crypto_major avg `-0.7464` n `8`; equity avg `-0.4755` n `168`; fx avg `0.0142` n `6`; index avg `-0.0379` n `27`; metal avg `0.0426` n `21`; unknown avg `218.2697` n `1145`
- 24h: commodity avg `-0.2914` n `13`; crypto_alt avg `0.1521` n `239`; crypto_major avg `1.1275` n `8`; equity avg `1.4715` n `168`; fx avg `0.0217` n `6`; index avg `0.1631` n `27`; metal avg `0.1323` n `20`; unknown avg `174.9772` n `992`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1481`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1432`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1191`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1188`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0944`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0887`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0842`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0652`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal

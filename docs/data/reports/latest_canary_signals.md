# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T12:22:27.086364+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0189` n `13`; crypto_alt avg `-0.0941` n `239`; crypto_major avg `-0.2647` n `8`; equity avg `-0.0749` n `168`; fx avg `0.0072` n `6`; index avg `-0.0066` n `27`; metal avg `-0.0274` n `20`; unknown avg `0.3439` n `1264`
- 1h: commodity avg `-0.0206` n `13`; crypto_alt avg `0.7353` n `239`; crypto_major avg `0.473` n `8`; equity avg `0.4802` n `168`; fx avg `-0.0006` n `6`; index avg `0.0621` n `27`; metal avg `0.0091` n `20`; unknown avg `234.8703` n `1254`
- 4h: commodity avg `-0.0085` n `13`; crypto_alt avg `0.555` n `239`; crypto_major avg `0.5115` n `8`; equity avg `0.3514` n `168`; fx avg `-0.0079` n `6`; index avg `0.0346` n `27`; metal avg `-0.0246` n `20`; unknown avg `231.7205` n `1166`
- 24h: commodity avg `0.0795` n `13`; crypto_alt avg `-2.4308` n `239`; crypto_major avg `-0.9284` n `8`; equity avg `0.6039` n `168`; fx avg `-0.0005` n `6`; index avg `0.0997` n `27`; metal avg `-0.081` n `20`; unknown avg `47.4157` n `1075`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1481`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1217`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1205`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1089`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0909`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0764`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0651`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0635`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal

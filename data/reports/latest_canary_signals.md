# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T20:37:32.968252+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `2.0726` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `1.5499` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0155` n `13`; crypto_alt avg `-0.1511` n `240`; crypto_major avg `-0.1232` n `8`; equity avg `-0.016` n `169`; fx avg `0.0052` n `6`; index avg `-0.013` n `27`; metal avg `-0.047` n `21`; unknown avg `0.7649` n `1278`
- 1h: commodity avg `0.0522` n `13`; crypto_alt avg `-0.2983` n `240`; crypto_major avg `-0.3508` n `8`; equity avg `-0.3437` n `169`; fx avg `0.0035` n `6`; index avg `-0.0652` n `27`; metal avg `-0.0856` n `21`; unknown avg `2.949` n `1252`
- 4h: commodity avg `0.0607` n `13`; crypto_alt avg `0.875` n `240`; crypto_major avg `1.614` n `8`; equity avg `-0.4586` n `169`; fx avg `0.0191` n `6`; index avg `-0.0608` n `27`; metal avg `0.0641` n `21`; unknown avg `1.3065` n `1252`
- 24h: commodity avg `-0.3715` n `13`; crypto_alt avg `-1.1066` n `240`; crypto_major avg `-0.9027` n `8`; equity avg `-0.8958` n `169`; fx avg `0.2486` n `6`; index avg `-0.1951` n `27`; metal avg `0.3975` n `21`; unknown avg `32.8081` n `1121`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1543`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1421`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1207`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1178`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.113`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1104`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.107`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal

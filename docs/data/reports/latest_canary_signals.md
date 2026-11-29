# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T16:07:27.441532+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.7934` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0097` n `13`; crypto_alt avg `0.0959` n `239`; crypto_major avg `0.0426` n `8`; equity avg `-0.0333` n `168`; fx avg `-0.0042` n `6`; index avg `0.0009` n `27`; metal avg `0.0017` n `20`; unknown avg `14.4377` n `1247`
- 1h: commodity avg `0.0125` n `13`; crypto_alt avg `0.2529` n `239`; crypto_major avg `0.1827` n `8`; equity avg `-0.0185` n `168`; fx avg `-0.0006` n `6`; index avg `-0.0014` n `27`; metal avg `-0.0003` n `20`; unknown avg `1.7301` n `1251`
- 4h: commodity avg `-0.0537` n `13`; crypto_alt avg `1.6575` n `239`; crypto_major avg `1.8694` n `8`; equity avg `0.7663` n `168`; fx avg `0.0243` n `6`; index avg `0.0787` n `27`; metal avg `0.076` n `20`; unknown avg `1.8526` n `1234`
- 24h: commodity avg `0.0538` n `13`; crypto_alt avg `0.3822` n `239`; crypto_major avg `1.3126` n `8`; equity avg `1.6551` n `168`; fx avg `0.0066` n `6`; index avg `0.1942` n `27`; metal avg `0.0606` n `20`; unknown avg `49.7838` n `1067`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1568`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1338`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1288`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1174`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0765`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0692`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0631`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.063`, n `668`, weak_sample_signal

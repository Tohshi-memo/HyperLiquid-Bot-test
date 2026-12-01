# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T04:07:31.298453+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.6451` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.5609` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0008` n `13`; crypto_alt avg `0.015` n `239`; crypto_major avg `0.1314` n `8`; equity avg `0.1015` n `168`; fx avg `-0.0035` n `6`; index avg `0.016` n `27`; metal avg `0.0349` n `21`; unknown avg `-0.0931` n `1247`
- 1h: commodity avg `0.1852` n `13`; crypto_alt avg `-0.136` n `239`; crypto_major avg `-0.0316` n `8`; equity avg `-0.8082` n `168`; fx avg `0.009` n `6`; index avg `-0.083` n `27`; metal avg `0.1008` n `21`; unknown avg `17.3861` n `1247`
- 4h: commodity avg `0.3253` n `13`; crypto_alt avg `1.776` n `239`; crypto_major avg `1.8389` n `8`; equity avg `0.278` n `168`; fx avg `0.021` n `6`; index avg `0.0471` n `27`; metal avg `0.1938` n `21`; unknown avg `1.4742` n `1211`
- 24h: commodity avg `-0.2553` n `13`; crypto_alt avg `2.8041` n `239`; crypto_major avg `1.8399` n `8`; equity avg `2.3299` n `168`; fx avg `-0.1556` n `6`; index avg `0.2501` n `27`; metal avg `-0.4255` n `21`; unknown avg `101.2902` n `1049`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.101`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0612`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0542`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0491`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0473`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0463`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0451`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0444`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0429`, n `668`, weak_sample_signal

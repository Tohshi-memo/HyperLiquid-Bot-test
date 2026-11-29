# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T14:52:28.704009+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.9442` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.7512` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0019` n `13`; crypto_alt avg `0.1576` n `239`; crypto_major avg `0.0114` n `8`; equity avg `0.0763` n `168`; fx avg `0.0116` n `6`; index avg `0.0116` n `27`; metal avg `0.0173` n `20`; unknown avg `-0.2245` n `1265`
- 1h: commodity avg `0.0122` n `13`; crypto_alt avg `0.1992` n `239`; crypto_major avg `0.4216` n `8`; equity avg `0.1806` n `168`; fx avg `0.0112` n `6`; index avg `0.0124` n `27`; metal avg `0.0629` n `20`; unknown avg `0.4889` n `1251`
- 4h: commodity avg `-0.038` n `13`; crypto_alt avg `2.497` n `239`; crypto_major avg `2.9062` n `8`; equity avg `1.4508` n `168`; fx avg `0.0183` n `6`; index avg `0.1575` n `27`; metal avg `0.155` n `20`; unknown avg `1.9566` n `1242`
- 24h: commodity avg `0.0468` n `13`; crypto_alt avg `-0.3902` n `239`; crypto_major avg `1.0489` n `8`; equity avg `1.6376` n `168`; fx avg `0.0253` n `6`; index avg `0.2019` n `27`; metal avg `0.0475` n `20`; unknown avg `47.8247` n `1073`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1569`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.136`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1285`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1192`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0943`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.067`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0623`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0619`, n `668`, weak_sample_signal

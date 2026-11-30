# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T23:22:24.487276+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.4184` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.3859` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `1.6638` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0144` n `13`; crypto_alt avg `0.1541` n `239`; crypto_major avg `0.1344` n `8`; equity avg `-0.0311` n `168`; fx avg `0.0012` n `6`; index avg `-0.0071` n `27`; metal avg `-0.0292` n `21`; unknown avg `0.0261` n `1265`
- 1h: commodity avg `0.0658` n `13`; crypto_alt avg `0.7176` n `239`; crypto_major avg `0.8555` n `8`; equity avg `0.5051` n `168`; fx avg `0.0038` n `6`; index avg `0.0695` n `27`; metal avg `0.0623` n `21`; unknown avg `1.0601` n `1259`
- 4h: commodity avg `0.0551` n `13`; crypto_alt avg `1.9327` n `239`; crypto_major avg `2.441` n `8`; equity avg `0.7772` n `168`; fx avg `0.002` n `6`; index avg `0.0464` n `27`; metal avg `0.0226` n `21`; unknown avg `56.3536` n `1207`
- 24h: commodity avg `-0.3319` n `13`; crypto_alt avg `2.7859` n `239`; crypto_major avg `2.6722` n `8`; equity avg `3.4255` n `168`; fx avg `-0.255` n `6`; index avg `0.3613` n `27`; metal avg `-0.5389` n `21`; unknown avg `55.3617` n `1055`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1059`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0798`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0731`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0626`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0599`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0551`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.052`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0445`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0441`, n `668`, weak_sample_signal

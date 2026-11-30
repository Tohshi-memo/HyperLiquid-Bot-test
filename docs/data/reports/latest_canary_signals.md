# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T02:52:31.446551+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.2549` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.1096` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.5344` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0426` n `13`; crypto_alt avg `0.3619` n `239`; crypto_major avg `0.2731` n `8`; equity avg `0.2063` n `168`; fx avg `-0.0009` n `6`; index avg `0.0078` n `27`; metal avg `0.0649` n `21`; unknown avg `0.2962` n `1261`
- 1h: commodity avg `0.0772` n `13`; crypto_alt avg `0.5945` n `239`; crypto_major avg `0.9174` n `8`; equity avg `-0.0437` n `168`; fx avg `-0.0651` n `6`; index avg `0.0013` n `27`; metal avg `-0.031` n `21`; unknown avg `0.0093` n `1253`
- 4h: commodity avg `-0.0102` n `13`; crypto_alt avg `1.7151` n `239`; crypto_major avg `2.2447` n `8`; equity avg `0.7103` n `168`; fx avg `-0.0702` n `6`; index avg `0.1037` n `27`; metal avg `0.1351` n `21`; unknown avg `1115.1707` n `1201`
- 24h: commodity avg `-0.022` n `13`; crypto_alt avg `1.0745` n `239`; crypto_major avg `2.0506` n `8`; equity avg `1.3238` n `168`; fx avg `-0.0393` n `6`; index avg `0.1929` n `27`; metal avg `0.0614` n `20`; unknown avg `183.973` n `972`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1522`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1487`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1221`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1218`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0954`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.072`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0709`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0627`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T01:22:32.389322+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `4.5691` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `4.2474` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `4.1677` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_metal_divergence: score `1.8864` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `1.6678` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.1777` n `13`; crypto_alt avg `-0.037` n `240`; crypto_major avg `0.1687` n `8`; equity avg `0.0033` n `206`; fx avg `-0.007` n `6`; index avg `-0.0012` n `27`; metal avg `0.0725` n `21`; unknown avg `0.1816` n `1507`
- 1h: commodity avg `0.3596` n `13`; crypto_alt avg `1.7092` n `240`; crypto_major avg `1.9267` n `8`; equity avg `0.2589` n `206`; fx avg `-0.007` n `6`; index avg `0.0193` n `27`; metal avg `0.0403` n `21`; unknown avg `2.0419` n `1455`
- 4h: commodity avg `0.3691` n `13`; crypto_alt avg `3.8395` n `240`; crypto_major avg `4.6165` n `8`; equity avg `0.4488` n `206`; fx avg `-0.0316` n `6`; index avg `-0.0054` n `27`; metal avg `0.0474` n `21`; unknown avg `15.7688` n `1371`
- 24h: commodity avg `-0.0373` n `13`; crypto_alt avg `4.3806` n `240`; crypto_major avg `4.4226` n `8`; equity avg `-0.3897` n `206`; fx avg `-0.1418` n `6`; index avg `-0.1412` n `27`; metal avg `-0.0931` n `21`; unknown avg `5.7857` n `1102`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1768`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1687`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1468`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1366`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1351`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1331`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1136`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1065`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1061`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal

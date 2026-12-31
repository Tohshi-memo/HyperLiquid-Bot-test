# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T01:52:31.973081+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.9566` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.7707` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `2.667` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.1241` n `13`; crypto_alt avg `-0.3584` n `240`; crypto_major avg `-0.1227` n `8`; equity avg `0.0229` n `206`; fx avg `-0.0098` n `6`; index avg `0.0068` n `27`; metal avg `0.0671` n `21`; unknown avg `0.7442` n `1509`
- 1h: commodity avg `0.2544` n `13`; crypto_alt avg `0.2323` n `240`; crypto_major avg `0.4369` n `8`; equity avg `0.12` n `206`; fx avg `-0.0189` n `6`; index avg `0.0161` n `27`; metal avg `0.121` n `21`; unknown avg `1.4292` n `1479`
- 4h: commodity avg `0.2682` n `13`; crypto_alt avg `2.6271` n `240`; crypto_major avg `3.0389` n `8`; equity avg `0.3719` n `206`; fx avg `-0.0414` n `6`; index avg `0.0091` n `27`; metal avg `0.0823` n `21`; unknown avg `8.2793` n `1383`
- 24h: commodity avg `-0.13` n `13`; crypto_alt avg `3.8305` n `240`; crypto_major avg `3.4895` n `8`; equity avg `-0.7247` n `206`; fx avg `-0.1719` n `6`; index avg `-0.1616` n `27`; metal avg `-0.1592` n `21`; unknown avg `2.0611` n `1102`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1761`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1684`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1477`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1372`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1369`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1332`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1143`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1091`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1059`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal

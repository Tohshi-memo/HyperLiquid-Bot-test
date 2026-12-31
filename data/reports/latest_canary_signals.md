# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T01:07:44.523543+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `4.7652` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `4.4753` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `4.2903` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_metal_divergence: score `2.2857` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_commodity_crypto_divergence: score `2.0595` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_equity_divergence: score `1.9519` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.151` n `13`; crypto_alt avg `0.9211` n `240`; crypto_major avg `1.0459` n `8`; equity avg `0.1827` n `206`; fx avg `-0.0154` n `6`; index avg `0.0103` n `27`; metal avg `-0.0388` n `21`; unknown avg `0.378` n `1479`
- 1h: commodity avg `0.2018` n `13`; crypto_alt avg `2.0456` n `240`; crypto_major avg `2.2613` n `8`; equity avg `0.3094` n `206`; fx avg `-0.0035` n `6`; index avg `0.0145` n `27`; metal avg `-0.0244` n `21`; unknown avg `3.1872` n `1449`
- 4h: commodity avg `0.2548` n `13`; crypto_alt avg `4.0111` n `240`; crypto_major avg `4.7301` n `8`; equity avg `0.4398` n `206`; fx avg `-0.0312` n `6`; index avg `-0.0097` n `27`; metal avg `-0.0351` n `21`; unknown avg `17.6659` n `1371`
- 24h: commodity avg `-0.2116` n `13`; crypto_alt avg `4.7715` n `240`; crypto_major avg `4.4289` n `8`; equity avg `-0.4235` n `206`; fx avg `-0.1258` n `6`; index avg `-0.1545` n `27`; metal avg `-0.1646` n `21`; unknown avg `6.1224` n `1102`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1788`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1706`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1457`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1362`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1349`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1324`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.107`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1022`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1003`, n `668`, weak_sample_signal

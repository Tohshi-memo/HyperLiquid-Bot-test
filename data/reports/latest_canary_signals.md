# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T23:37:37.814291+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.3756` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.0336` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `1.707` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0152` n `13`; crypto_alt avg `0.2154` n `240`; crypto_major avg `0.3321` n `8`; equity avg `0.1602` n `206`; fx avg `-0.003` n `6`; index avg `0.0216` n `27`; metal avg `0.0165` n `21`; unknown avg `9.2078` n `1507`
- 1h: commodity avg `-0.0069` n `13`; crypto_alt avg `0.1918` n `240`; crypto_major avg `0.5382` n `8`; equity avg `0.0288` n `206`; fx avg `-0.0223` n `6`; index avg `0.004` n `27`; metal avg `-0.0329` n `21`; unknown avg `5.7623` n `1471`
- 4h: commodity avg `0.3552` n `13`; crypto_alt avg `1.8634` n `240`; crypto_major avg `2.3888` n `8`; equity avg `0.6818` n `206`; fx avg `-0.0044` n `6`; index avg `0.0497` n `27`; metal avg `0.0132` n `21`; unknown avg `3.6536` n `1193`
- 24h: commodity avg `-0.446` n `13`; crypto_alt avg `2.3624` n `240`; crypto_major avg `1.9186` n `8`; equity avg `-0.5236` n `206`; fx avg `-0.0652` n `6`; index avg `-0.1081` n `27`; metal avg `-0.1921` n `21`; unknown avg `3.2506` n `1148`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1855`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.175`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1439`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1366`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1352`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1297`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1113`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1038`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal

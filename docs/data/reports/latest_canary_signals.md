# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T00:52:51.083729+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `3.5308` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `3.3893` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `3.3067` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0338` n `13`; crypto_alt avg `0.1721` n `240`; crypto_major avg `0.1913` n `8`; equity avg `-0.0023` n `206`; fx avg `0.0038` n `6`; index avg `0.0056` n `27`; metal avg `0.0061` n `21`; unknown avg `1.7759` n `1483`
- 1h: commodity avg `0.0236` n `13`; crypto_alt avg `1.1675` n `240`; crypto_major avg `1.4005` n `8`; equity avg `0.1595` n `206`; fx avg `-0.0207` n `6`; index avg `0.0051` n `27`; metal avg `0.039` n `21`; unknown avg `4.182` n `1421`
- 4h: commodity avg `0.1397` n `13`; crypto_alt avg `2.9122` n `240`; crypto_major avg `3.529` n `8`; equity avg `0.2223` n `206`; fx avg `-0.0132` n `6`; index avg `-0.0265` n `27`; metal avg `-0.0018` n `21`; unknown avg `6.3756` n `1175`
- 24h: commodity avg `-0.4745` n `13`; crypto_alt avg `3.461` n `240`; crypto_major avg `3.0774` n `8`; equity avg `-0.5663` n `206`; fx avg `-0.1164` n `6`; index avg `-0.1574` n `27`; metal avg `-0.2712` n `21`; unknown avg `5.2588` n `1102`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1818`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1734`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1452`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1369`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1361`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1304`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1116`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1007`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T22:22:39.544805+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.7525` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_metal_divergence: score `1.7466` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `1.563` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_equity_divergence: score `1.5473` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0138` n `13`; crypto_alt avg `0.8721` n `240`; crypto_major avg `0.9032` n `8`; equity avg `0.148` n `206`; fx avg `0.0057` n `6`; index avg `0.007` n `27`; metal avg `0.0206` n `21`; unknown avg `6.5274` n `1511`
- 1h: commodity avg `0.0146` n `13`; crypto_alt avg `1.7208` n `240`; crypto_major avg `1.8235` n `8`; equity avg `0.2605` n `206`; fx avg `0.0297` n `6`; index avg `0.0032` n `27`; metal avg `0.0769` n `21`; unknown avg `3.8992` n `1451`
- 4h: commodity avg `0.2216` n `13`; crypto_alt avg `1.4118` n `240`; crypto_major avg `1.8372` n `8`; equity avg `0.2899` n `206`; fx avg `0.0071` n `6`; index avg `0.0003` n `27`; metal avg `0.0847` n `21`; unknown avg `2.4901` n `1207`
- 24h: commodity avg `-0.5054` n `13`; crypto_alt avg `2.1251` n `240`; crypto_major avg `1.3785` n `8`; equity avg `-0.5226` n `206`; fx avg `-0.0635` n `6`; index avg `-0.1053` n `27`; metal avg `-0.2118` n `21`; unknown avg `1.4624` n `1152`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1843`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1727`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1428`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.136`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.132`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1287`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1104`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1021`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `-0.0905`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T00:07:34.493254+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.0885` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.5823` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.027` n `13`; crypto_alt avg `0.0634` n `240`; crypto_major avg `0.1966` n `8`; equity avg `0.0338` n `206`; fx avg `-0.0327` n `6`; index avg `0.0009` n `27`; metal avg `0.0245` n `21`; unknown avg `0.0942` n `1459`
- 1h: commodity avg `-0.0364` n `13`; crypto_alt avg `0.411` n `240`; crypto_major avg `0.4191` n `8`; equity avg `-0.0008` n `206`; fx avg `-0.0394` n `6`; index avg `-0.0114` n `27`; metal avg `-0.0297` n `21`; unknown avg `0.8721` n `1455`
- 4h: commodity avg `0.2831` n `13`; crypto_alt avg `1.778` n `240`; crypto_major avg `2.1257` n `8`; equity avg `0.5434` n `206`; fx avg `-0.0361` n `6`; index avg `0.0229` n `27`; metal avg `0.0372` n `21`; unknown avg `5.7769` n `1185`
- 24h: commodity avg `-0.5101` n `13`; crypto_alt avg `2.4526` n `240`; crypto_major avg `1.9179` n `8`; equity avg `-0.5192` n `206`; fx avg `-0.1337` n `6`; index avg `-0.1164` n `27`; metal avg `-0.2137` n `21`; unknown avg `3.1437` n `1142`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1854`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1753`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1439`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1362`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1359`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1296`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1112`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1036`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal

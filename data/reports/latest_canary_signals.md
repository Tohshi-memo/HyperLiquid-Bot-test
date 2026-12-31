# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T02:22:32.461647+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.0671` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `2.0342` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0103` n `13`; crypto_alt avg `0.3685` n `240`; crypto_major avg `0.2761` n `8`; equity avg `0.1031` n `206`; fx avg `-0.0105` n `6`; index avg `0.0122` n `27`; metal avg `-0.0163` n `21`; unknown avg `-0.1848` n `1509`
- 1h: commodity avg `-0.0187` n `13`; crypto_alt avg `-0.3509` n `240`; crypto_major avg `-0.5481` n `8`; equity avg `-0.0441` n `206`; fx avg `-0.0378` n `6`; index avg `0.0169` n `27`; metal avg `0.1334` n `21`; unknown avg `0.4353` n `1483`
- 4h: commodity avg `0.3354` n `13`; crypto_alt avg `1.6896` n `240`; crypto_major avg `2.1712` n `8`; equity avg `0.137` n `206`; fx avg `-0.0991` n `6`; index avg `0.0084` n `27`; metal avg `0.1041` n `21`; unknown avg `2.3589` n `1407`
- 24h: commodity avg `-0.0227` n `13`; crypto_alt avg `4.1103` n `240`; crypto_major avg `3.717` n `8`; equity avg `-0.6188` n `206`; fx avg `-0.2101` n `6`; index avg `-0.1424` n `27`; metal avg `-0.0798` n `21`; unknown avg `2.0638` n `1102`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1748`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1672`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1439`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1366`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1355`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1326`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.114`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1074`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T05:07:32.851845+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0274` n `13`; crypto_alt avg `-0.0036` n `240`; crypto_major avg `-0.0791` n `8`; equity avg `-0.026` n `206`; fx avg `-0.0044` n `6`; index avg `-0.0068` n `27`; metal avg `-0.0449` n `21`; unknown avg `0.2591` n `1481`
- 1h: commodity avg `0.0032` n `13`; crypto_alt avg `0.2927` n `240`; crypto_major avg `0.1532` n `8`; equity avg `-0.0166` n `206`; fx avg `0.0067` n `6`; index avg `0.0003` n `27`; metal avg `0.0263` n `21`; unknown avg `2.2458` n `1479`
- 4h: commodity avg `0.3131` n `13`; crypto_alt avg `0.1927` n `240`; crypto_major avg `0.257` n `8`; equity avg `0.1071` n `206`; fx avg `-0.0552` n `6`; index avg `0.0373` n `27`; metal avg `1.5044` n `21`; unknown avg `1.8898` n `1463`
- 24h: commodity avg `0.1516` n `13`; crypto_alt avg `3.9738` n `240`; crypto_major avg `4.0868` n `8`; equity avg `-0.5442` n `206`; fx avg `-0.1586` n `6`; index avg `-0.15` n `27`; metal avg `1.1291` n `21`; unknown avg `159.774` n `1100`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1747`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1676`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1385`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1329`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.123`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.116`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1092`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1086`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1062`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal

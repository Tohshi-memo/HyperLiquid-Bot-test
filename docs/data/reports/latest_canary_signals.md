# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T11:22:53.166908+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0046` n `13`; crypto_alt avg `0.2397` n `240`; crypto_major avg `0.4242` n `8`; equity avg `0.0673` n `206`; fx avg `-0.0203` n `6`; index avg `0.0054` n `27`; metal avg `0.0175` n `21`; unknown avg `0.2974` n `1506`
- 1h: commodity avg `-0.0096` n `13`; crypto_alt avg `0.4068` n `240`; crypto_major avg `0.5331` n `8`; equity avg `0.1697` n `206`; fx avg `-0.0218` n `6`; index avg `0.0149` n `27`; metal avg `-0.0856` n `21`; unknown avg `0.769` n `1482`
- 4h: commodity avg `-0.2165` n `13`; crypto_alt avg `1.176` n `240`; crypto_major avg `0.7097` n `8`; equity avg `0.1256` n `206`; fx avg `-0.0403` n `6`; index avg `-0.0147` n `27`; metal avg `-0.2836` n `21`; unknown avg `1.9859` n `1434`
- 24h: commodity avg `-0.9314` n `13`; crypto_alt avg `2.2074` n `240`; crypto_major avg `0.6988` n `8`; equity avg `-0.6801` n `206`; fx avg `-0.2325` n `6`; index avg `-0.0379` n `27`; metal avg `-0.6529` n `21`; unknown avg `1.313` n `1069`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1699`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1591`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1255`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1191`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1186`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal

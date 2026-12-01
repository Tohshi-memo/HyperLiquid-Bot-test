# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T08:37:27.518161+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0015` n `13`; crypto_alt avg `0.0272` n `239`; crypto_major avg `0.1551` n `8`; equity avg `-0.0292` n `168`; fx avg `0.0134` n `6`; index avg `-0.0075` n `27`; metal avg `0.0245` n `21`; unknown avg `0.6654` n `1265`
- 1h: commodity avg `0.0433` n `13`; crypto_alt avg `-0.19` n `239`; crypto_major avg `-0.125` n `8`; equity avg `0.266` n `168`; fx avg `0.0472` n `6`; index avg `0.0276` n `27`; metal avg `0.0667` n `21`; unknown avg `6.9738` n `1247`
- 4h: commodity avg `0.197` n `13`; crypto_alt avg `-0.3696` n `239`; crypto_major avg `-0.2975` n `8`; equity avg `-0.4465` n `168`; fx avg `0.0997` n `6`; index avg `-0.0454` n `27`; metal avg `0.1601` n `21`; unknown avg `1.1533` n `1219`
- 24h: commodity avg `-0.0977` n `13`; crypto_alt avg `2.2589` n `239`; crypto_major avg `1.9741` n `8`; equity avg `1.4378` n `168`; fx avg `-0.0135` n `6`; index avg `0.1077` n `27`; metal avg `-0.0762` n `21`; unknown avg `0.1945` n `1069`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1099`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0688`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0513`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0492`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0453`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0414`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0394`, n `668`, weak_sample_signal

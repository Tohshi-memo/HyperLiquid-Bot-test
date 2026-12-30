# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T11:37:48.536216+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0292` n `13`; crypto_alt avg `0.0614` n `240`; crypto_major avg `0.0063` n `8`; equity avg `0.0133` n `206`; fx avg `-0.0069` n `6`; index avg `0.002` n `27`; metal avg `-0.0363` n `21`; unknown avg `0.1438` n `1504`
- 1h: commodity avg `-0.034` n `13`; crypto_alt avg `0.5113` n `240`; crypto_major avg `0.7306` n `8`; equity avg `0.1551` n `206`; fx avg `-0.0259` n `6`; index avg `0.0114` n `27`; metal avg `-0.1132` n `21`; unknown avg `0.0614` n `1486`
- 4h: commodity avg `-0.2014` n `13`; crypto_alt avg `0.8293` n `240`; crypto_major avg `0.6605` n `8`; equity avg `0.1548` n `206`; fx avg `-0.046` n `6`; index avg `-0.011` n `27`; metal avg `-0.2747` n `21`; unknown avg `3.6685` n `1442`
- 24h: commodity avg `-0.8494` n `13`; crypto_alt avg `2.1329` n `240`; crypto_major avg `0.5366` n `8`; equity avg `-0.737` n `206`; fx avg `-0.2561` n `6`; index avg `-0.0467` n `27`; metal avg `-0.8011` n `21`; unknown avg `1.1443` n `1069`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1694`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1586`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1256`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1192`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.118`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0923`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0883`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal

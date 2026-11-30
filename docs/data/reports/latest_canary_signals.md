# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T01:22:23.362071+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0438` n `13`; crypto_alt avg `0.236` n `239`; crypto_major avg `0.1806` n `8`; equity avg `-0.0509` n `168`; fx avg `0.0211` n `6`; index avg `0.0091` n `27`; metal avg `0.0202` n `21`; unknown avg `1.7654` n `1259`
- 1h: commodity avg `-0.0723` n `13`; crypto_alt avg `0.2385` n `239`; crypto_major avg `0.3023` n `8`; equity avg `0.5029` n `168`; fx avg `-0.0042` n `6`; index avg `0.0484` n `27`; metal avg `0.0615` n `21`; unknown avg `51.7824` n `1257`
- 4h: commodity avg `-0.1921` n `13`; crypto_alt avg `0.3962` n `239`; crypto_major avg `0.6923` n `8`; equity avg `0.8134` n `168`; fx avg `0.0159` n `6`; index avg `0.1022` n `27`; metal avg `0.1704` n `21`; unknown avg `867.6795` n `1169`
- 24h: commodity avg `-0.2504` n `13`; crypto_alt avg `0.814` n `239`; crypto_major avg `1.7586` n `8`; equity avg `2.1912` n `168`; fx avg `0.0314` n `6`; index avg `0.2577` n `27`; metal avg `0.2243` n `20`; unknown avg `180.2548` n `984`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1527`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1501`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1274`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1244`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0672`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0618`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0544`, n `668`, weak_sample_signal

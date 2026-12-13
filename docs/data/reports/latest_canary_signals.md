# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T17:07:28.285751+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0139` n `13`; crypto_alt avg `0.0578` n `240`; crypto_major avg `0.0655` n `8`; equity avg `0.059` n `169`; fx avg `-0.0031` n `6`; index avg `0.0269` n `27`; metal avg `-0.001` n `21`; unknown avg `0.3184` n `1229`
- 1h: commodity avg `-0.0128` n `13`; crypto_alt avg `-0.2364` n `240`; crypto_major avg `-0.2756` n `8`; equity avg `-0.0004` n `169`; fx avg `-0.0111` n `6`; index avg `0.0042` n `27`; metal avg `-0.0031` n `21`; unknown avg `0.0567` n `1221`
- 4h: commodity avg `0.0259` n `13`; crypto_alt avg `-0.3537` n `240`; crypto_major avg `-0.1464` n `8`; equity avg `-0.0841` n `169`; fx avg `-0.0038` n `6`; index avg `-0.0124` n `27`; metal avg `-0.0106` n `21`; unknown avg `0.1436` n `1205`
- 24h: commodity avg `-0.0798` n `13`; crypto_alt avg `-0.2275` n `240`; crypto_major avg `0.1264` n `8`; equity avg `0.0513` n `169`; fx avg `0.0052` n `6`; index avg `0.0095` n `27`; metal avg `0.0175` n `21`; unknown avg `2.2578` n `1060`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1513`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1474`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1374`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1143`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1141`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1059`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1047`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.1001`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0994`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal

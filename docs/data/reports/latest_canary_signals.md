# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T10:52:24.734679+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0089` n `13`; crypto_alt avg `0.0476` n `240`; crypto_major avg `0.0929` n `8`; equity avg `-0.0016` n `212`; fx avg `-0.0041` n `6`; index avg `0.0013` n `27`; metal avg `-0.0015` n `21`; unknown avg `0.1335` n `1505`
- 1h: commodity avg `-0.0068` n `13`; crypto_alt avg `0.3896` n `240`; crypto_major avg `0.1853` n `8`; equity avg `-0.002` n `212`; fx avg `-0.004` n `6`; index avg `0.0` n `27`; metal avg `0.0071` n `21`; unknown avg `-0.0609` n `1479`
- 4h: commodity avg `-0.0526` n `13`; crypto_alt avg `0.3029` n `240`; crypto_major avg `0.5398` n `8`; equity avg `-0.069` n `212`; fx avg `-0.0039` n `6`; index avg `-0.001` n `27`; metal avg `-0.0019` n `21`; unknown avg `1.495` n `1417`
- 24h: commodity avg `-0.0874` n `13`; crypto_alt avg `-0.973` n `240`; crypto_major avg `-1.095` n `8`; equity avg `-0.6198` n `212`; fx avg `-0.0834` n `6`; index avg `-0.0648` n `27`; metal avg `0.2463` n `21`; unknown avg `-0.0926` n `1058`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1497`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1317`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1316`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1314`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1206`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1184`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1166`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0971`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0964`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0943`, n `668`, weak_sample_signal

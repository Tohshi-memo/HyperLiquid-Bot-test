# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T04:07:28.329339+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0001` n `13`; crypto_alt avg `0.2479` n `240`; crypto_major avg `0.137` n `8`; equity avg `0.1944` n `168`; fx avg `-0.0094` n `6`; index avg `0.0198` n `27`; metal avg `0.0795` n `21`; unknown avg `0.9699` n `1244`
- 1h: commodity avg `-0.0095` n `13`; crypto_alt avg `0.1692` n `240`; crypto_major avg `0.0741` n `8`; equity avg `0.1896` n `168`; fx avg `0.0048` n `6`; index avg `-0.0101` n `27`; metal avg `0.2201` n `21`; unknown avg `160.7869` n `1248`
- 4h: commodity avg `0.1305` n `13`; crypto_alt avg `0.0512` n `240`; crypto_major avg `-0.076` n `8`; equity avg `-0.8801` n `168`; fx avg `-0.0086` n `6`; index avg `-0.0894` n `27`; metal avg `0.0218` n `21`; unknown avg `0.959` n `1248`
- 24h: commodity avg `1.0243` n `13`; crypto_alt avg `-1.4463` n `240`; crypto_major avg `-1.4941` n `8`; equity avg `0.411` n `168`; fx avg `0.0438` n `6`; index avg `0.0555` n `27`; metal avg `-0.1464` n `21`; unknown avg `2.2256` n `1104`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0757`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0685`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0633`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0486`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.045`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.044`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0436`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0433`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0428`, n `668`, weak_sample_signal

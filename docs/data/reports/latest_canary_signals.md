# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T08:52:46.296347+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1207` n `13`; crypto_alt avg `-0.032` n `240`; crypto_major avg `-0.0508` n `8`; equity avg `0.0626` n `188`; fx avg `0.0051` n `6`; index avg `0.013` n `27`; metal avg `0.0455` n `21`; unknown avg `0.0203` n `1374`
- 1h: commodity avg `-0.0421` n `13`; crypto_alt avg `0.0706` n `240`; crypto_major avg `-0.1098` n `8`; equity avg `-0.2514` n `188`; fx avg `0.0095` n `6`; index avg `-0.0242` n `27`; metal avg `-0.0121` n `21`; unknown avg `0.1439` n `1310`
- 4h: commodity avg `-0.3889` n `13`; crypto_alt avg `0.3125` n `240`; crypto_major avg `0.2238` n `8`; equity avg `0.1587` n `188`; fx avg `0.0339` n `6`; index avg `0.0218` n `27`; metal avg `0.2163` n `21`; unknown avg `2.1963` n `1276`
- 24h: commodity avg `-0.2181` n `13`; crypto_alt avg `1.5048` n `240`; crypto_major avg `2.8559` n `8`; equity avg `-0.3027` n `188`; fx avg `-0.0355` n `6`; index avg `0.0352` n `27`; metal avg `0.0673` n `21`; unknown avg `3.4032` n `1018`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1582`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1017`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0806`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0772`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0765`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0706`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0667`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0652`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0625`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T18:22:36.249689+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.88` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.045` n `13`; crypto_alt avg `-0.0014` n `240`; crypto_major avg `-0.0863` n `8`; equity avg `0.0233` n `206`; fx avg `-0.0027` n `6`; index avg `0.0066` n `27`; metal avg `0.0321` n `21`; unknown avg `0.3397` n `1374`
- 1h: commodity avg `0.0477` n `13`; crypto_alt avg `0.0072` n `240`; crypto_major avg `-0.3271` n `8`; equity avg `-0.0827` n `206`; fx avg `0.0018` n `6`; index avg `-0.0044` n `27`; metal avg `-0.0027` n `21`; unknown avg `1.0995` n `1348`
- 4h: commodity avg `-0.3204` n `13`; crypto_alt avg `-0.3854` n `240`; crypto_major avg `0.0728` n `8`; equity avg `0.303` n `206`; fx avg `-0.0341` n `6`; index avg `0.0369` n `27`; metal avg `-0.1405` n `21`; unknown avg `157.2931` n `1300`
- 24h: commodity avg `-0.8805` n `13`; crypto_alt avg `-4.0137` n `240`; crypto_major avg `-3.361` n `8`; equity avg `-1.7154` n `206`; fx avg `0.0609` n `6`; index avg `-0.0888` n `27`; metal avg `-0.5182` n `21`; unknown avg `179.1472` n `989`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1539`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1237`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1232`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1229`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1132`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1049`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1031`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1008`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0957`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0921`, n `668`, weak_sample_signal

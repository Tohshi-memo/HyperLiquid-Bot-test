# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T18:22:25.584830+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0238` n `13`; crypto_alt avg `0.085` n `240`; crypto_major avg `0.0964` n `8`; equity avg `0.0211` n `169`; fx avg `0.0076` n `6`; index avg `0.0046` n `27`; metal avg `-0.0005` n `21`; unknown avg `-0.0968` n `1279`
- 1h: commodity avg `-0.0345` n `13`; crypto_alt avg `0.1908` n `240`; crypto_major avg `0.368` n `8`; equity avg `0.0874` n `169`; fx avg `0.0171` n `6`; index avg `0.0076` n `27`; metal avg `0.0052` n `21`; unknown avg `1.5431` n `1265`
- 4h: commodity avg `-0.0344` n `13`; crypto_alt avg `-0.1757` n `240`; crypto_major avg `0.2485` n `8`; equity avg `-0.0235` n `169`; fx avg `0.0019` n `6`; index avg `-0.0062` n `27`; metal avg `0.0099` n `21`; unknown avg `0.8595` n `1205`
- 24h: commodity avg `-0.0258` n `13`; crypto_alt avg `0.2845` n `240`; crypto_major avg `1.0705` n `8`; equity avg `0.2188` n `169`; fx avg `0.0111` n `6`; index avg `0.029` n `27`; metal avg `0.0318` n `21`; unknown avg `4.711` n `1060`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1479`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1464`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1327`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.109`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1052`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1037`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0994`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0987`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal

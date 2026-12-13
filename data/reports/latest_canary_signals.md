# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T03:37:34.807515+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0158` n `13`; crypto_alt avg `0.086` n `240`; crypto_major avg `0.2183` n `8`; equity avg `0.0386` n `169`; fx avg `-0.0014` n `6`; index avg `0.0108` n `27`; metal avg `0.0015` n `21`; unknown avg `0.3935` n `1276`
- 1h: commodity avg `-0.0091` n `13`; crypto_alt avg `-0.045` n `240`; crypto_major avg `0.3206` n `8`; equity avg `0.0695` n `169`; fx avg `-0.0068` n `6`; index avg `-0.0043` n `27`; metal avg `0.012` n `21`; unknown avg `1.4812` n `1262`
- 4h: commodity avg `0.0159` n `13`; crypto_alt avg `0.8863` n `240`; crypto_major avg `1.1838` n `8`; equity avg `0.2719` n `169`; fx avg `-0.0025` n `6`; index avg `0.0226` n `27`; metal avg `0.0169` n `21`; unknown avg `2.3863` n `1248`
- 24h: commodity avg `0.066` n `13`; crypto_alt avg `0.0448` n `240`; crypto_major avg `0.9213` n `8`; equity avg `0.2814` n `169`; fx avg `0.0096` n `6`; index avg `-0.0039` n `27`; metal avg `0.0127` n `21`; unknown avg `110.6105` n `1097`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1564`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1314`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1134`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1008`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.1`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0956`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T18:52:29.075818+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0121` n `13`; crypto_alt avg `-0.236` n `240`; crypto_major avg `-0.0321` n `8`; equity avg `0.1062` n `169`; fx avg `-0.008` n `6`; index avg `0.0094` n `27`; metal avg `0.0007` n `21`; unknown avg `0.4343` n `1271`
- 1h: commodity avg `-0.0032` n `13`; crypto_alt avg `-0.0363` n `240`; crypto_major avg `0.0481` n `8`; equity avg `0.2885` n `169`; fx avg `-0.0044` n `6`; index avg `0.0233` n `27`; metal avg `-0.0086` n `21`; unknown avg `8.1157` n `1249`
- 4h: commodity avg `-0.0101` n `13`; crypto_alt avg `0.1252` n `240`; crypto_major avg `0.5647` n `8`; equity avg `0.2926` n `169`; fx avg `0.0097` n `6`; index avg `0.0579` n `27`; metal avg `0.0491` n `21`; unknown avg `174.7444` n `1207`
- 24h: commodity avg `0.1069` n `13`; crypto_alt avg `5.6509` n `240`; crypto_major avg `6.7407` n `8`; equity avg `1.9561` n `169`; fx avg `0.0515` n `6`; index avg `0.131` n `27`; metal avg `0.1814` n `21`; unknown avg `28.1747` n `1071`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1392`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1266`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1063`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0999`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0775`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0771`, n `668`, weak_sample_signal

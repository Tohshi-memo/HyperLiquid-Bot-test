# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T01:07:37.367884+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0797` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0054` n `13`; crypto_alt avg `-0.5395` n `240`; crypto_major avg `-0.9814` n `8`; equity avg `-1.2807` n `169`; fx avg `0.0183` n `6`; index avg `-0.1173` n `27`; metal avg `-0.1887` n `21`; unknown avg `4.3749` n `1249`
- 1h: commodity avg `-0.0121` n `13`; crypto_alt avg `-0.6317` n `240`; crypto_major avg `-0.9127` n `8`; equity avg `-1.8961` n `169`; fx avg `0.0097` n `6`; index avg `-0.2828` n `27`; metal avg `-0.3294` n `21`; unknown avg `2.0575` n `1249`
- 4h: commodity avg `-0.146` n `13`; crypto_alt avg `-0.9235` n `240`; crypto_major avg `-1.3246` n `8`; equity avg `-2.048` n `169`; fx avg `-0.0523` n `6`; index avg `-0.2449` n `27`; metal avg `-0.0295` n `21`; unknown avg `21.2296` n `1199`
- 24h: commodity avg `-0.0549` n `13`; crypto_alt avg `3.616` n `240`; crypto_major avg `5.3761` n `8`; equity avg `-0.5566` n `169`; fx avg `-0.025` n `6`; index avg `-0.0523` n `27`; metal avg `0.1221` n `21`; unknown avg `65.2896` n `1033`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1763`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1541`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1457`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1114`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1027`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal

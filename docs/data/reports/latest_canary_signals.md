# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T13:37:30.397512+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0167` n `13`; crypto_alt avg `-0.1508` n `240`; crypto_major avg `-0.387` n `8`; equity avg `-0.175` n `188`; fx avg `-0.0024` n `6`; index avg `-0.0158` n `27`; metal avg `-0.0761` n `21`; unknown avg `92.0762` n `1376`
- 1h: commodity avg `-0.0036` n `13`; crypto_alt avg `-0.3447` n `240`; crypto_major avg `-0.8031` n `8`; equity avg `-0.2771` n `188`; fx avg `0.002` n `6`; index avg `-0.0192` n `27`; metal avg `-0.0464` n `21`; unknown avg `94.1993` n `1358`
- 4h: commodity avg `0.1028` n `13`; crypto_alt avg `-0.3296` n `240`; crypto_major avg `-0.6396` n `8`; equity avg `-0.2858` n `188`; fx avg `-0.0498` n `6`; index avg `-0.0268` n `27`; metal avg `-0.0939` n `21`; unknown avg `52.2203` n `1344`
- 24h: commodity avg `-0.7059` n `13`; crypto_alt avg `2.038` n `240`; crypto_major avg `2.3966` n `8`; equity avg `0.0051` n `188`; fx avg `-0.0805` n `6`; index avg `0.0851` n `27`; metal avg `0.1853` n `21`; unknown avg `2.7216` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1538`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0753`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0608`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T14:07:29.954446+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1077` n `13`; crypto_alt avg `-0.0949` n `240`; crypto_major avg `-0.1769` n `8`; equity avg `-0.1638` n `169`; fx avg `-0.0023` n `6`; index avg `-0.0154` n `27`; metal avg `-0.0822` n `21`; unknown avg `0.0513` n `1263`
- 1h: commodity avg `0.0488` n `13`; crypto_alt avg `0.2712` n `240`; crypto_major avg `0.5544` n `8`; equity avg `0.0507` n `169`; fx avg `-0.0012` n `6`; index avg `0.0151` n `27`; metal avg `0.0524` n `21`; unknown avg `-0.0208` n `1263`
- 4h: commodity avg `-0.1857` n `13`; crypto_alt avg `-0.0561` n `240`; crypto_major avg `0.3083` n `8`; equity avg `-0.4538` n `169`; fx avg `-0.0483` n `6`; index avg `-0.0212` n `27`; metal avg `0.2222` n `21`; unknown avg `-0.2859` n `1251`
- 24h: commodity avg `0.0622` n `13`; crypto_alt avg `-0.2951` n `240`; crypto_major avg `-0.4138` n `8`; equity avg `-0.9827` n `169`; fx avg `-0.0372` n `6`; index avg `-0.052` n `27`; metal avg `-0.3722` n `21`; unknown avg `0.1114` n `1013`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1585`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1149`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1084`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1082`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1073`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1064`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.098`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0779`, n `668`, weak_sample_signal

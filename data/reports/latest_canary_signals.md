# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T18:07:29.691248+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0217` n `13`; crypto_alt avg `0.0121` n `240`; crypto_major avg `-0.1519` n `8`; equity avg `-0.017` n `169`; fx avg `0.0042` n `6`; index avg `-0.0018` n `27`; metal avg `0.0436` n `21`; unknown avg `1.004` n `1257`
- 1h: commodity avg `0.0741` n `13`; crypto_alt avg `0.5766` n `240`; crypto_major avg `0.1431` n `8`; equity avg `-0.0503` n `169`; fx avg `-0.0186` n `6`; index avg `0.0001` n `27`; metal avg `0.0527` n `21`; unknown avg `0.5063` n `1255`
- 4h: commodity avg `-0.1722` n `13`; crypto_alt avg `0.9006` n `240`; crypto_major avg `0.6761` n `8`; equity avg `0.523` n `169`; fx avg `-0.0675` n `6`; index avg `0.19` n `27`; metal avg `0.1047` n `21`; unknown avg `4.4648` n `1245`
- 24h: commodity avg `-1.2633` n `13`; crypto_alt avg `-0.1641` n `240`; crypto_major avg `-2.0542` n `8`; equity avg `-0.0724` n `169`; fx avg `-0.1528` n `6`; index avg `0.021` n `27`; metal avg `-0.1236` n `21`; unknown avg `6.9819` n `996`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1836`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1206`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1169`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1126`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1092`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.101`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0954`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal

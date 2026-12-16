# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T11:37:30.922890+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0277` n `13`; crypto_alt avg `-0.1263` n `240`; crypto_major avg `0.0227` n `8`; equity avg `0.1432` n `169`; fx avg `-0.01` n `6`; index avg `0.0121` n `27`; metal avg `0.0834` n `21`; unknown avg `1.5228` n `1280`
- 1h: commodity avg `0.0635` n `13`; crypto_alt avg `-0.1186` n `240`; crypto_major avg `0.468` n `8`; equity avg `0.3514` n `169`; fx avg `-0.0671` n `6`; index avg `0.0479` n `27`; metal avg `0.148` n `21`; unknown avg `1.5703` n `1264`
- 4h: commodity avg `0.0208` n `13`; crypto_alt avg `-0.3985` n `240`; crypto_major avg `-0.3487` n `8`; equity avg `0.0597` n `169`; fx avg `-0.0081` n `6`; index avg `0.0149` n `27`; metal avg `-0.268` n `21`; unknown avg `-0.1738` n `1204`
- 24h: commodity avg `0.1359` n `13`; crypto_alt avg `0.0198` n `240`; crypto_major avg `-0.5524` n `8`; equity avg `0.7262` n `169`; fx avg `0.0713` n `6`; index avg `-0.0376` n `27`; metal avg `-0.2466` n `21`; unknown avg `43.9136` n `1146`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1996`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1662`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1636`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1472`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1423`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1228`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.113`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0973`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal

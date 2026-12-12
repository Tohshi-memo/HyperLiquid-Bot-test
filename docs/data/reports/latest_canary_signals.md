# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T10:36:50.281971+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0294` n `13`; crypto_alt avg `-0.0138` n `240`; crypto_major avg `-0.0751` n `8`; equity avg `-0.0136` n `169`; fx avg `0.0027` n `6`; index avg `-0.0029` n `27`; metal avg `-0.0025` n `21`; unknown avg `0.132` n `1279`
- 1h: commodity avg `0.1499` n `13`; crypto_alt avg `-0.1331` n `240`; crypto_major avg `0.0055` n `8`; equity avg `-0.0051` n `169`; fx avg `-0.0061` n `6`; index avg `-0.0072` n `27`; metal avg `0.0028` n `21`; unknown avg `-0.1375` n `1263`
- 4h: commodity avg `0.0761` n `13`; crypto_alt avg `-0.2939` n `240`; crypto_major avg `0.0072` n `8`; equity avg `-0.0126` n `169`; fx avg `-0.0092` n `6`; index avg `0.0004` n `27`; metal avg `-0.0319` n `21`; unknown avg `0.3389` n `1221`
- 24h: commodity avg `-0.6358` n `13`; crypto_alt avg `0.1248` n `240`; crypto_major avg `0.9249` n `8`; equity avg `0.6122` n `169`; fx avg `-0.1377` n `6`; index avg `0.1398` n `27`; metal avg `0.0051` n `21`; unknown avg `5.5472` n `1109`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1688`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1178`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0976`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0962`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal

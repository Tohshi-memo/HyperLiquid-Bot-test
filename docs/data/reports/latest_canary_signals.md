# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T08:37:26.196693+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0168` n `13`; crypto_alt avg `-0.2198` n `240`; crypto_major avg `-0.2685` n `8`; equity avg `-0.0599` n `169`; fx avg `0.0057` n `6`; index avg `-0.0093` n `27`; metal avg `-0.0087` n `21`; unknown avg `0.0004` n `1271`
- 1h: commodity avg `-0.0596` n `13`; crypto_alt avg `0.0009` n `240`; crypto_major avg `-0.2114` n `8`; equity avg `-0.0909` n `169`; fx avg `0.001` n `6`; index avg `-0.016` n `27`; metal avg `-0.0326` n `21`; unknown avg `0.084` n `1223`
- 4h: commodity avg `-0.1098` n `13`; crypto_alt avg `-0.4975` n `240`; crypto_major avg `-0.0265` n `8`; equity avg `-0.02` n `169`; fx avg `-0.0073` n `6`; index avg `0.0014` n `27`; metal avg `-0.0245` n `21`; unknown avg `0.3243` n `1197`
- 24h: commodity avg `-0.827` n `13`; crypto_alt avg `0.8415` n `240`; crypto_major avg `0.7025` n `8`; equity avg `2.008` n `169`; fx avg `-0.1193` n `6`; index avg `0.2732` n `27`; metal avg `0.1968` n `21`; unknown avg `2.0309` n `1072`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1699`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1143`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1142`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.105`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1012`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0948`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal

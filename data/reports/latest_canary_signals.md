# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T09:52:23.789390+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0477` n `13`; crypto_alt avg `-0.1394` n `240`; crypto_major avg `-0.0868` n `8`; equity avg `-0.0277` n `169`; fx avg `-0.0017` n `6`; index avg `-0.0022` n `27`; metal avg `-0.0075` n `21`; unknown avg `-0.0206` n `1275`
- 1h: commodity avg `0.0238` n `13`; crypto_alt avg `-0.1839` n `240`; crypto_major avg `0.0055` n `8`; equity avg `0.0634` n `169`; fx avg `0.0012` n `6`; index avg `0.0087` n `27`; metal avg `-0.0028` n `21`; unknown avg `0.198` n `1259`
- 4h: commodity avg `-0.088` n `13`; crypto_alt avg `-0.4048` n `240`; crypto_major avg `-0.0317` n `8`; equity avg `0.0963` n `169`; fx avg `-0.0054` n `6`; index avg `0.0113` n `27`; metal avg `-0.0336` n `21`; unknown avg `0.1992` n `1197`
- 24h: commodity avg `-0.8783` n `13`; crypto_alt avg `0.3391` n `240`; crypto_major avg `0.7616` n `8`; equity avg `1.3053` n `169`; fx avg `-0.1188` n `6`; index avg `0.2351` n `27`; metal avg `0.0494` n `21`; unknown avg `5.9034` n `1111`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1695`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1165`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1136`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1041`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0959`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0939`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0921`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0911`, n `668`, weak_sample_signal

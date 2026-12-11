# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T09:37:28.947346+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0151` n `13`; crypto_alt avg `0.1997` n `240`; crypto_major avg `0.0838` n `8`; equity avg `0.0519` n `169`; fx avg `-0.0206` n `6`; index avg `0.0009` n `27`; metal avg `-0.0848` n `21`; unknown avg `-0.0741` n `1271`
- 1h: commodity avg `0.0387` n `13`; crypto_alt avg `-0.0574` n `240`; crypto_major avg `-0.3408` n `8`; equity avg `0.2489` n `169`; fx avg `-0.0045` n `6`; index avg `0.008` n `27`; metal avg `0.0562` n `21`; unknown avg `33.7661` n `1216`
- 4h: commodity avg `-0.2022` n `13`; crypto_alt avg `-0.2483` n `240`; crypto_major avg `-0.3677` n `8`; equity avg `0.1889` n `169`; fx avg `0.0303` n `6`; index avg `-0.0005` n `27`; metal avg `0.4316` n `21`; unknown avg `491.7629` n `1044`
- 24h: commodity avg `-0.3913` n `13`; crypto_alt avg `-2.2271` n `240`; crypto_major avg `-2.3012` n `8`; equity avg `-3.3828` n `169`; fx avg `-0.107` n `6`; index avg `-0.5196` n `27`; metal avg `-0.5622` n `21`; unknown avg `-0.0621` n `998`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1608`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1603`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1367`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1187`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1165`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal

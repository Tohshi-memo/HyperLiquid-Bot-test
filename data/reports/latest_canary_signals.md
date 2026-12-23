# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T06:52:40.862097+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0523` n `13`; crypto_alt avg `0.1003` n `240`; crypto_major avg `0.1212` n `8`; equity avg `-0.0086` n `188`; fx avg `0.0048` n `6`; index avg `0.004` n `27`; metal avg `0.0327` n `21`; unknown avg `-0.1021` n `1376`
- 1h: commodity avg `-0.0857` n `13`; crypto_alt avg `0.0764` n `240`; crypto_major avg `0.1756` n `8`; equity avg `-0.0703` n `188`; fx avg `-0.0161` n `6`; index avg `-0.0136` n `27`; metal avg `0.0137` n `21`; unknown avg `-0.0667` n `1330`
- 4h: commodity avg `-0.1631` n `13`; crypto_alt avg `0.0619` n `240`; crypto_major avg `-0.0647` n `8`; equity avg `-0.2605` n `188`; fx avg `-0.0249` n `6`; index avg `-0.0238` n `27`; metal avg `-0.225` n `21`; unknown avg `-0.3` n `1314`
- 24h: commodity avg `0.2536` n `13`; crypto_alt avg `2.2049` n `240`; crypto_major avg `3.7489` n `8`; equity avg `-1.2574` n `188`; fx avg `-0.0107` n `6`; index avg `-0.0869` n `27`; metal avg `-0.0799` n `21`; unknown avg `4.5367` n `1016`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1306`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1085`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0722`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0692`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0664`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0642`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0622`, n `668`, weak_sample_signal

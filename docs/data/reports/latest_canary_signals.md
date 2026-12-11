# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T22:07:41.690277+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0681` n `13`; crypto_alt avg `-0.125` n `240`; crypto_major avg `-0.0985` n `8`; equity avg `0.0364` n `169`; fx avg `-0.015` n `6`; index avg `0.0012` n `27`; metal avg `-0.0117` n `21`; unknown avg `2.2905` n `1259`
- 1h: commodity avg `-0.1192` n `13`; crypto_alt avg `0.1342` n `240`; crypto_major avg `0.2501` n `8`; equity avg `0.1577` n `169`; fx avg `-0.0083` n `6`; index avg `0.0176` n `27`; metal avg `0.0881` n `21`; unknown avg `0.255` n `1205`
- 4h: commodity avg `-0.3239` n `13`; crypto_alt avg `-0.6323` n `240`; crypto_major avg `-0.056` n `8`; equity avg `-0.2562` n `169`; fx avg `-0.0042` n `6`; index avg `-0.0426` n `27`; metal avg `0.0868` n `21`; unknown avg `0.3055` n `1171`
- 24h: commodity avg `-1.4111` n `13`; crypto_alt avg `-0.0981` n `240`; crypto_major avg `-1.4305` n `8`; equity avg `0.9614` n `169`; fx avg `-0.0657` n `6`; index avg `0.1041` n `27`; metal avg `0.3119` n `21`; unknown avg `5.6845` n `962`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1771`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1208`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1115`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1103`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1087`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1026`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal

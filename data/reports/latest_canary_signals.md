# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T16:52:30.578217+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0006` n `13`; crypto_alt avg `-0.0339` n `240`; crypto_major avg `0.1398` n `8`; equity avg `0.0269` n `170`; fx avg `-0.001` n `6`; index avg `-0.0076` n `27`; metal avg `0.0071` n `21`; unknown avg `0.1581` n `1285`
- 1h: commodity avg `-0.0055` n `13`; crypto_alt avg `0.0746` n `240`; crypto_major avg `0.2952` n `8`; equity avg `0.0688` n `170`; fx avg `-0.0043` n `6`; index avg `0.007` n `27`; metal avg `0.0096` n `21`; unknown avg `2.3773` n `1257`
- 4h: commodity avg `0.0162` n `13`; crypto_alt avg `-0.0715` n `240`; crypto_major avg `-0.1797` n `8`; equity avg `0.0333` n `170`; fx avg `0.0159` n `6`; index avg `-0.0031` n `27`; metal avg `0.0133` n `21`; unknown avg `0.8691` n `1255`
- 24h: commodity avg `0.0413` n `13`; crypto_alt avg `-1.4049` n `240`; crypto_major avg `-0.75` n `8`; equity avg `-0.5235` n `170`; fx avg `0.0` n `6`; index avg `-0.0347` n `27`; metal avg `-0.0163` n `21`; unknown avg `0.1077` n `1002`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0877`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0657`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0634`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T02:37:30.721014+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0003` n `13`; crypto_alt avg `-0.0662` n `240`; crypto_major avg `-0.0911` n `8`; equity avg `-0.0423` n `170`; fx avg `-0.0005` n `6`; index avg `-0.0028` n `27`; metal avg `-0.0018` n `21`; unknown avg `0.729` n `1284`
- 1h: commodity avg `-0.011` n `13`; crypto_alt avg `-0.6839` n `240`; crypto_major avg `-0.7006` n `8`; equity avg `-0.1531` n `170`; fx avg `-0.0012` n `6`; index avg `-0.0114` n `27`; metal avg `-0.0104` n `21`; unknown avg `0.138` n `1266`
- 4h: commodity avg `-0.0145` n `13`; crypto_alt avg `-1.0786` n `240`; crypto_major avg `-0.8116` n `8`; equity avg `-0.1596` n `170`; fx avg `-0.0053` n `6`; index avg `-0.0158` n `27`; metal avg `-0.0163` n `21`; unknown avg `-0.1359` n `1234`
- 24h: commodity avg `-0.0474` n `13`; crypto_alt avg `-0.5255` n `240`; crypto_major avg `-0.3701` n `8`; equity avg `-0.2324` n `170`; fx avg `-0.003` n `6`; index avg `-0.0177` n `27`; metal avg `-0.02` n `21`; unknown avg `4.8977` n `930`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1177`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0595`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal

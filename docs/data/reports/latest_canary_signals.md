# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T19:07:59.404640+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0408` n `13`; crypto_alt avg `0.0515` n `240`; crypto_major avg `-0.073` n `8`; equity avg `-0.0984` n `188`; fx avg `-0.0` n `6`; index avg `0.0013` n `27`; metal avg `-0.0165` n `21`; unknown avg `0.5315` n `1272`
- 1h: commodity avg `0.0499` n `13`; crypto_alt avg `0.1976` n `240`; crypto_major avg `-0.0769` n `8`; equity avg `-0.0584` n `188`; fx avg `0.0079` n `6`; index avg `0.014` n `27`; metal avg `0.0291` n `21`; unknown avg `-0.2924` n `1272`
- 4h: commodity avg `-0.012` n `13`; crypto_alt avg `-0.3388` n `240`; crypto_major avg `-0.4793` n `8`; equity avg `0.7354` n `188`; fx avg `-0.075` n `6`; index avg `0.0619` n `27`; metal avg `0.0345` n `21`; unknown avg `2.9107` n `1260`
- 24h: commodity avg `0.1948` n `13`; crypto_alt avg `-3.8636` n `240`; crypto_major avg `-3.7141` n `8`; equity avg `-0.0544` n `187`; fx avg `-0.1284` n `6`; index avg `-0.0013` n `27`; metal avg `-0.2194` n `21`; unknown avg `-1.4903` n `858`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1297`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0963`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0764`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.069`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0675`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0595`, n `668`, weak_sample_signal

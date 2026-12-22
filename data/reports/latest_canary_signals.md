# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T12:07:33.170368+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0093` n `13`; crypto_alt avg `-0.2624` n `240`; crypto_major avg `-0.1816` n `8`; equity avg `0.0494` n `188`; fx avg `0.0116` n `6`; index avg `0.0048` n `27`; metal avg `0.0466` n `21`; unknown avg `0.8255` n `1328`
- 1h: commodity avg `0.1406` n `13`; crypto_alt avg `-0.4845` n `240`; crypto_major avg `-0.6366` n `8`; equity avg `-0.1272` n `188`; fx avg `0.0182` n `6`; index avg `-0.014` n `27`; metal avg `0.0208` n `21`; unknown avg `0.8342` n `1250`
- 4h: commodity avg `0.3126` n `13`; crypto_alt avg `0.5647` n `240`; crypto_major avg `1.1865` n `8`; equity avg `-0.0151` n `188`; fx avg `0.0375` n `6`; index avg `-0.0442` n `27`; metal avg `0.0067` n `21`; unknown avg `0.1323` n `1212`
- 24h: commodity avg `0.8479` n `13`; crypto_alt avg `-1.0663` n `240`; crypto_major avg `-0.5826` n `8`; equity avg `-2.7491` n `187`; fx avg `0.0912` n `6`; index avg `-0.3146` n `27`; metal avg `-0.4654` n `21`; unknown avg `0.0927` n `994`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1228`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0807`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0773`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0655`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0638`, n `668`, weak_sample_signal

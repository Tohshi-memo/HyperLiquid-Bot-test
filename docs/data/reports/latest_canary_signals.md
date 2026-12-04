# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T00:52:47.578089+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0047` n `13`; crypto_alt avg `-0.3603` n `240`; crypto_major avg `-0.09` n `8`; equity avg `0.1476` n `169`; fx avg `-0.0115` n `6`; index avg `0.0197` n `27`; metal avg `0.0459` n `21`; unknown avg `0.0881` n `1267`
- 1h: commodity avg `-0.0118` n `13`; crypto_alt avg `-0.3831` n `240`; crypto_major avg `0.2359` n `8`; equity avg `0.3685` n `169`; fx avg `-0.0444` n `6`; index avg `0.0649` n `27`; metal avg `0.065` n `21`; unknown avg `0.0554` n `1243`
- 4h: commodity avg `0.0111` n `13`; crypto_alt avg `0.504` n `240`; crypto_major avg `1.0865` n `8`; equity avg `0.977` n `169`; fx avg `-0.0627` n `6`; index avg `0.1042` n `27`; metal avg `-0.0382` n `21`; unknown avg `20.6583` n `1223`
- 24h: commodity avg `-0.4463` n `13`; crypto_alt avg `-2.5046` n `240`; crypto_major avg `-3.5814` n `8`; equity avg `3.6809` n `169`; fx avg `-0.2016` n `6`; index avg `0.337` n `27`; metal avg `0.5802` n `21`; unknown avg `158.6449` n `1028`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1032`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0652`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0602`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0595`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.053`, n `668`, weak_sample_signal

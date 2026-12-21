# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T04:52:27.787969+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0158` n `13`; crypto_alt avg `-0.0158` n `240`; crypto_major avg `0.1225` n `8`; equity avg `0.2108` n `170`; fx avg `-0.0105` n `6`; index avg `0.0324` n `27`; metal avg `0.1025` n `21`; unknown avg `2.6231` n `1285`
- 1h: commodity avg `0.0801` n `13`; crypto_alt avg `0.2645` n `240`; crypto_major avg `0.2689` n `8`; equity avg `0.3868` n `170`; fx avg `-0.0497` n `6`; index avg `0.0468` n `27`; metal avg `0.1539` n `21`; unknown avg `0.3863` n `1251`
- 4h: commodity avg `0.2066` n `13`; crypto_alt avg `0.2426` n `240`; crypto_major avg `-0.1341` n `8`; equity avg `1.3121` n `170`; fx avg `-0.0703` n `6`; index avg `0.1132` n `27`; metal avg `-0.0613` n `21`; unknown avg `0.7626` n `1235`
- 24h: commodity avg `0.1132` n `13`; crypto_alt avg `-1.6613` n `240`; crypto_major avg `-0.9721` n `8`; equity avg `0.8956` n `170`; fx avg `-0.127` n `6`; index avg `0.083` n `27`; metal avg `0.263` n `21`; unknown avg `1.45` n `978`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1121`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0851`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0727`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0695`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0675`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0657`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal

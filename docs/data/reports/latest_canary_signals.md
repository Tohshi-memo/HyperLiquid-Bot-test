# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T03:07:25.961396+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0392` n `13`; crypto_alt avg `-0.0405` n `240`; crypto_major avg `0.0334` n `8`; equity avg `0.2525` n `169`; fx avg `-0.0155` n `6`; index avg `0.0129` n `27`; metal avg `0.0059` n `21`; unknown avg `5.1421` n `1256`
- 1h: commodity avg `-0.1005` n `13`; crypto_alt avg `-0.4541` n `240`; crypto_major avg `-0.2488` n `8`; equity avg `0.2118` n `169`; fx avg `0.0053` n `6`; index avg `-0.0008` n `27`; metal avg `-0.0389` n `21`; unknown avg `4.5158` n `1262`
- 4h: commodity avg `-0.2938` n `13`; crypto_alt avg `-0.3168` n `240`; crypto_major avg `-0.3035` n `8`; equity avg `-0.9361` n `169`; fx avg `0.0725` n `6`; index avg `-0.1657` n `27`; metal avg `-0.4597` n `21`; unknown avg `89.0023` n `1230`
- 24h: commodity avg `-0.0952` n `13`; crypto_alt avg `-2.2575` n `240`; crypto_major avg `-3.3107` n `8`; equity avg `-4.3967` n `169`; fx avg `-0.0944` n `6`; index avg `-0.572` n `27`; metal avg `-1.2936` n `21`; unknown avg `576.3382` n `1012`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.192`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1645`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1447`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1245`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1138`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0886`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0784`, n `668`, weak_sample_signal

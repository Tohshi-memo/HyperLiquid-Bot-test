# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T16:22:30.866572+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1002` n `13`; crypto_alt avg `-0.0172` n `240`; crypto_major avg `-0.0263` n `8`; equity avg `-0.2663` n `188`; fx avg `-0.0204` n `6`; index avg `-0.0281` n `27`; metal avg `0.0007` n `21`; unknown avg `0.9416` n `1292`
- 1h: commodity avg `-0.2432` n `13`; crypto_alt avg `-0.2797` n `240`; crypto_major avg `0.0149` n `8`; equity avg `0.1125` n `188`; fx avg `-0.0356` n `6`; index avg `-0.0027` n `27`; metal avg `0.0641` n `21`; unknown avg `0.315` n `1256`
- 4h: commodity avg `0.0581` n `13`; crypto_alt avg `-0.8067` n `240`; crypto_major avg `-0.139` n `8`; equity avg `-0.8143` n `187`; fx avg `0.006` n `6`; index avg `-0.122` n `27`; metal avg `-0.1364` n `21`; unknown avg `0.3635` n `1254`
- 24h: commodity avg `0.0123` n `13`; crypto_alt avg `-3.3782` n `240`; crypto_major avg `-2.2907` n `8`; equity avg `-0.1658` n `187`; fx avg `-0.1091` n `6`; index avg `-0.0248` n `27`; metal avg `-0.1926` n `21`; unknown avg `-0.7185` n `860`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1247`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0752`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0749`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0738`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0705`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0671`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0583`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0572`, n `668`, weak_sample_signal

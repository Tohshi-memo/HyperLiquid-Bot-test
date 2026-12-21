# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T23:22:30.377935+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0151` n `13`; crypto_alt avg `0.16` n `240`; crypto_major avg `0.1742` n `8`; equity avg `0.1248` n `188`; fx avg `0.004` n `6`; index avg `0.0033` n `27`; metal avg `0.0276` n `21`; unknown avg `4.2632` n `1280`
- 1h: commodity avg `0.011` n `13`; crypto_alt avg `0.1194` n `240`; crypto_major avg `0.1135` n `8`; equity avg `0.4201` n `188`; fx avg `0.0011` n `6`; index avg `0.0465` n `27`; metal avg `0.0361` n `21`; unknown avg `3.966` n `1258`
- 4h: commodity avg `0.1756` n `13`; crypto_alt avg `0.3776` n `240`; crypto_major avg `0.5634` n `8`; equity avg `0.534` n `188`; fx avg `-0.0023` n `6`; index avg `0.072` n `27`; metal avg `0.0437` n `21`; unknown avg `2.4456` n `1072`
- 24h: commodity avg `0.3941` n `13`; crypto_alt avg `-2.4206` n `240`; crypto_major avg `-2.1329` n `8`; equity avg `0.4264` n `187`; fx avg `-0.0788` n `6`; index avg `0.0578` n `27`; metal avg `-0.3238` n `21`; unknown avg `1.5566` n `818`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1168`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0874`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0809`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal

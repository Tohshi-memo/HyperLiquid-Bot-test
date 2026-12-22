# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T02:37:42.554424+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0082` n `13`; crypto_alt avg `0.2556` n `240`; crypto_major avg `0.423` n `8`; equity avg `0.11` n `188`; fx avg `-0.0014` n `6`; index avg `0.0084` n `27`; metal avg `0.0049` n `21`; unknown avg `0.068` n `1288`
- 1h: commodity avg `0.0584` n `13`; crypto_alt avg `0.7218` n `240`; crypto_major avg `1.0162` n `8`; equity avg `-0.166` n `188`; fx avg `0.0248` n `6`; index avg `-0.0199` n `27`; metal avg `0.0441` n `21`; unknown avg `1.4269` n `1272`
- 4h: commodity avg `-0.0544` n `13`; crypto_alt avg `-0.0011` n `240`; crypto_major avg `0.2971` n `8`; equity avg `-0.0582` n `188`; fx avg `0.031` n `6`; index avg `-0.0344` n `27`; metal avg `0.0052` n `21`; unknown avg `4.0467` n `1246`
- 24h: commodity avg `0.1524` n `13`; crypto_alt avg `-2.0641` n `240`; crypto_major avg `-1.2226` n `8`; equity avg `-0.1356` n `187`; fx avg `-0.0181` n `6`; index avg `-0.0087` n `27`; metal avg `-0.2486` n `21`; unknown avg `0.4421` n `816`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1182`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0913`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0774`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.077`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0717`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0657`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0607`, n `668`, weak_sample_signal

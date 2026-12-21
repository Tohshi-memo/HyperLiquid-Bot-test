# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T23:52:29.247759+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0234` n `13`; crypto_alt avg `0.1555` n `240`; crypto_major avg `0.2464` n `8`; equity avg `0.0` n `188`; fx avg `0.0008` n `6`; index avg `-0.0112` n `27`; metal avg `0.0309` n `21`; unknown avg `1.2587` n `1292`
- 1h: commodity avg `0.0126` n `13`; crypto_alt avg `-0.1264` n `240`; crypto_major avg `-0.035` n `8`; equity avg `0.2522` n `188`; fx avg `0.0053` n `6`; index avg `0.0163` n `27`; metal avg `0.056` n `21`; unknown avg `3.7405` n `1254`
- 4h: commodity avg `0.1639` n `13`; crypto_alt avg `0.4218` n `240`; crypto_major avg `0.6266` n `8`; equity avg `0.4011` n `188`; fx avg `-0.0043` n `6`; index avg `0.0366` n `27`; metal avg `0.076` n `21`; unknown avg `2.7281` n `1072`
- 24h: commodity avg `0.4049` n `13`; crypto_alt avg `-2.5899` n `240`; crypto_major avg `-2.2201` n `8`; equity avg `0.1092` n `187`; fx avg `-0.0914` n `6`; index avg `0.0081` n `27`; metal avg `-0.3647` n `21`; unknown avg `1.9229` n `818`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1176`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0859`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.069`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0682`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0616`, n `668`, weak_sample_signal

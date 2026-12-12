# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T20:37:29.745678+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.014` n `13`; crypto_alt avg `-0.0346` n `240`; crypto_major avg `-0.02` n `8`; equity avg `-0.0118` n `169`; fx avg `0.0008` n `6`; index avg `-0.0006` n `27`; metal avg `-0.0024` n `21`; unknown avg `0.8383` n `1260`
- 1h: commodity avg `-0.0339` n `13`; crypto_alt avg `0.1927` n `240`; crypto_major avg `0.0738` n `8`; equity avg `0.03` n `169`; fx avg `0.0` n `6`; index avg `0.0006` n `27`; metal avg `-0.0077` n `21`; unknown avg `8.6729` n `1232`
- 4h: commodity avg `0.0385` n `13`; crypto_alt avg `-0.0542` n `240`; crypto_major avg `-0.5147` n `8`; equity avg `-0.0211` n `169`; fx avg `0.0019` n `6`; index avg `-0.0094` n `27`; metal avg `-0.0085` n `21`; unknown avg `5.593` n `1198`
- 24h: commodity avg `-0.1233` n `13`; crypto_alt avg `0.2189` n `240`; crypto_major avg `1.4696` n `8`; equity avg `0.6136` n `169`; fx avg `-0.0243` n `6`; index avg `0.0049` n `27`; metal avg `0.1014` n `21`; unknown avg `2.4764` n `1057`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1611`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1324`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1172`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1126`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0972`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0966`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0887`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal

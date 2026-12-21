# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T19:22:31.969503+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.065` n `13`; crypto_alt avg `-0.1973` n `240`; crypto_major avg `-0.0595` n `8`; equity avg `-0.0179` n `188`; fx avg `-0.0014` n `6`; index avg `0.0052` n `27`; metal avg `0.0103` n `21`; unknown avg `0.7217` n `1296`
- 1h: commodity avg `-0.0252` n `13`; crypto_alt avg `-0.0445` n `240`; crypto_major avg `-0.2476` n `8`; equity avg `-0.1571` n `188`; fx avg `0.001` n `6`; index avg `0.0141` n `27`; metal avg `0.0295` n `21`; unknown avg `0.8674` n `1268`
- 4h: commodity avg `-0.1232` n `13`; crypto_alt avg `-0.453` n `240`; crypto_major avg `-0.6398` n `8`; equity avg `0.3325` n `188`; fx avg `-0.0538` n `6`; index avg `0.0294` n `27`; metal avg `0.0596` n `21`; unknown avg `0.4451` n `1260`
- 24h: commodity avg `0.1295` n `13`; crypto_alt avg `-3.9898` n `240`; crypto_major avg `-3.7482` n `8`; equity avg `-0.166` n `187`; fx avg `-0.1283` n `6`; index avg `-0.0077` n `27`; metal avg `-0.2152` n `21`; unknown avg `-1.2799` n `858`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1298`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0966`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0766`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0673`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0596`, n `668`, weak_sample_signal

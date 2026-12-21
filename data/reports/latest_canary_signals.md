# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T18:52:37.318030+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0231` n `13`; crypto_alt avg `0.0112` n `240`; crypto_major avg `-0.0915` n `8`; equity avg `-0.0329` n `188`; fx avg `0.0035` n `6`; index avg `0.0061` n `27`; metal avg `0.024` n `21`; unknown avg `1.114` n `1294`
- 1h: commodity avg `-0.0296` n `13`; crypto_alt avg `0.0872` n `240`; crypto_major avg `-0.2078` n `8`; equity avg `-0.0065` n `188`; fx avg `0.0093` n `6`; index avg `0.0134` n `27`; metal avg `0.0147` n `21`; unknown avg `-0.1451` n `1268`
- 4h: commodity avg `-0.0292` n `13`; crypto_alt avg `-0.3054` n `240`; crypto_major avg `-0.1745` n `8`; equity avg `0.2763` n `188`; fx avg `-0.0525` n `6`; index avg `0.0058` n `27`; metal avg `-0.0273` n `21`; unknown avg `-0.2903` n `1260`
- 24h: commodity avg `0.1516` n `13`; crypto_alt avg `-3.4476` n `240`; crypto_major avg `-3.2026` n `8`; equity avg `0.1205` n `187`; fx avg `-0.1232` n `6`; index avg `-0.0028` n `27`; metal avg `-0.2022` n `21`; unknown avg `-1.2323` n `860`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1299`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0959`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0856`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0763`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0677`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0656`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0592`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T08:07:41.536437+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0247` n `13`; crypto_alt avg `0.0203` n `240`; crypto_major avg `-0.1123` n `8`; equity avg `-0.0401` n `169`; fx avg `-0.0342` n `6`; index avg `-0.0096` n `27`; metal avg `-0.0629` n `21`; unknown avg `0.5244` n `1232`
- 1h: commodity avg `-0.1049` n `13`; crypto_alt avg `0.0183` n `240`; crypto_major avg `-0.493` n `8`; equity avg `-0.2645` n `169`; fx avg `-0.0342` n `6`; index avg `-0.0431` n `27`; metal avg `-0.1383` n `21`; unknown avg `268.7258` n `1202`
- 4h: commodity avg `-0.1281` n `13`; crypto_alt avg `0.8296` n `240`; crypto_major avg `-0.1191` n `8`; equity avg `-0.2356` n `169`; fx avg `-0.0428` n `6`; index avg `-0.0433` n `27`; metal avg `-0.1593` n `21`; unknown avg `286.268` n `1128`
- 24h: commodity avg `-0.5081` n `13`; crypto_alt avg `1.9557` n `240`; crypto_major avg `1.3563` n `8`; equity avg `2.2354` n `169`; fx avg `-0.0157` n `6`; index avg `0.1186` n `27`; metal avg `-0.0692` n `21`; unknown avg `450.0403` n `1010`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1374`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1164`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0927`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0914`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0897`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0635`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0603`, n `668`, weak_sample_signal

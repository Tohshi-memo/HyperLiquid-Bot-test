# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T03:52:26.125979+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.6901` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0262` n `13`; crypto_alt avg `-0.1081` n `240`; crypto_major avg `-0.1496` n `8`; equity avg `-0.013` n `169`; fx avg `-0.0008` n `6`; index avg `0.0106` n `27`; metal avg `-0.0306` n `21`; unknown avg `0.1293` n `1274`
- 1h: commodity avg `0.0025` n `13`; crypto_alt avg `0.246` n `240`; crypto_major avg `0.1464` n `8`; equity avg `0.1285` n `169`; fx avg `-0.0` n `6`; index avg `0.0369` n `27`; metal avg `0.091` n `21`; unknown avg `1.101` n `1262`
- 4h: commodity avg `-0.1909` n `13`; crypto_alt avg `-0.7073` n `240`; crypto_major avg `-1.8206` n `8`; equity avg `-1.8422` n `169`; fx avg `-0.0255` n `6`; index avg `-0.1305` n `27`; metal avg `-0.4566` n `21`; unknown avg `4.8279` n `1238`
- 24h: commodity avg `-0.3233` n `13`; crypto_alt avg `1.5081` n `240`; crypto_major avg `2.9592` n `8`; equity avg `2.5334` n `169`; fx avg `0.0954` n `6`; index avg `0.1489` n `27`; metal avg `0.07` n `21`; unknown avg `154.0317` n `1006`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1369`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1235`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0914`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0664`, n `668`, weak_sample_signal

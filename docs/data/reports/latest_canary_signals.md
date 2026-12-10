# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T23:07:35.278445+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.222` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0302` n `13`; crypto_alt avg `-0.0368` n `240`; crypto_major avg `-0.0932` n `8`; equity avg `0.086` n `169`; fx avg `-0.0257` n `6`; index avg `0.0181` n `27`; metal avg `0.0736` n `21`; unknown avg `0.3475` n `1228`
- 1h: commodity avg `-0.0319` n `13`; crypto_alt avg `-0.6472` n `240`; crypto_major avg `-0.8336` n `8`; equity avg `-0.1277` n `169`; fx avg `-0.0237` n `6`; index avg `0.0006` n `27`; metal avg `0.0422` n `21`; unknown avg `1.816` n `1226`
- 4h: commodity avg `-0.2613` n `13`; crypto_alt avg `-1.2246` n `240`; crypto_major avg `-1.2877` n `8`; equity avg `-0.8426` n `169`; fx avg `-0.0546` n `6`; index avg `-0.0657` n `27`; metal avg `-0.1932` n `21`; unknown avg `3.9035` n `1140`
- 24h: commodity avg `-0.0054` n `13`; crypto_alt avg `-2.1579` n `240`; crypto_major avg `-4.4192` n `8`; equity avg `-5.2115` n `169`; fx avg `-0.187` n `6`; index avg `-0.5412` n `27`; metal avg `-1.265` n `21`; unknown avg `577.9837` n `1018`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1755`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1492`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1354`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1045`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0913`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0824`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T04:07:34.412296+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2747` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0288` n `13`; crypto_alt avg `0.1018` n `240`; crypto_major avg `0.0372` n `8`; equity avg `0.0486` n `169`; fx avg `0.0049` n `6`; index avg `-0.0006` n `27`; metal avg `0.0158` n `21`; unknown avg `-0.0697` n `1246`
- 1h: commodity avg `-0.0037` n `13`; crypto_alt avg `0.2834` n `240`; crypto_major avg `0.0407` n `8`; equity avg `0.1078` n `169`; fx avg `0.0117` n `6`; index avg `0.0195` n `27`; metal avg `0.0557` n `21`; unknown avg `1.0072` n `1246`
- 4h: commodity avg `-0.2288` n `13`; crypto_alt avg `-0.5063` n `240`; crypto_major avg `-1.4059` n `8`; equity avg `-1.7774` n `169`; fx avg `-0.0081` n `6`; index avg `-0.1312` n `27`; metal avg `-0.3662` n `21`; unknown avg `4.384` n `1246`
- 24h: commodity avg `-0.3008` n `13`; crypto_alt avg `1.4738` n `240`; crypto_major avg `2.6228` n `8`; equity avg `2.5451` n `169`; fx avg `0.08` n `6`; index avg `0.1416` n `27`; metal avg `0.0326` n `21`; unknown avg `153.6998` n `1006`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.135`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1223`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0887`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0787`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0617`, n `668`, weak_sample_signal

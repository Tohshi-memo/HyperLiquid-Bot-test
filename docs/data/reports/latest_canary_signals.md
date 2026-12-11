# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T16:52:38.506149+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.13` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0407` n `13`; crypto_alt avg `-0.2597` n `240`; crypto_major avg `-0.353` n `8`; equity avg `-0.4428` n `169`; fx avg `-0.0046` n `6`; index avg `-0.0201` n `27`; metal avg `-0.0498` n `21`; unknown avg `0.082` n `1273`
- 1h: commodity avg `0.0615` n `13`; crypto_alt avg `-0.1844` n `240`; crypto_major avg `-0.2335` n `8`; equity avg `0.3033` n `169`; fx avg `-0.0277` n `6`; index avg `0.0721` n `27`; metal avg `0.153` n `21`; unknown avg `2.6338` n `1249`
- 4h: commodity avg `-0.2033` n `13`; crypto_alt avg `-0.6214` n `240`; crypto_major avg `-0.9874` n `8`; equity avg `0.2886` n `169`; fx avg `-0.0915` n `6`; index avg `0.1426` n `27`; metal avg `-0.1597` n `21`; unknown avg `5.5393` n `1249`
- 24h: commodity avg `-1.1335` n `13`; crypto_alt avg `-1.4646` n `240`; crypto_major avg `-3.1562` n `8`; equity avg `-0.8696` n `169`; fx avg `-0.1529` n `6`; index avg `-0.0614` n `27`; metal avg `-0.3668` n `21`; unknown avg `5.838` n `1002`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1883`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1242`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1172`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1096`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1026`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0922`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal

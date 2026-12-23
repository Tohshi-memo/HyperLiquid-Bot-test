# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T00:52:43.351679+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.81` - Polymarket crypto volume is unusually high.
- 1h_index_leads_crypto: score `1.2242` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0083` n `13`; crypto_alt avg `-0.0384` n `240`; crypto_major avg `0.0624` n `8`; equity avg `-0.1361` n `188`; fx avg `-0.0229` n `6`; index avg `-0.0307` n `27`; metal avg `0.0175` n `21`; unknown avg `1.2553` n `1372`
- 1h: commodity avg `-0.0514` n `13`; crypto_alt avg `-0.8283` n `240`; crypto_major avg `-1.1633` n `8`; equity avg `0.0872` n `188`; fx avg `-0.0097` n `6`; index avg `0.0609` n `27`; metal avg `0.0156` n `21`; unknown avg `0.5004` n `1338`
- 4h: commodity avg `-0.1144` n `13`; crypto_alt avg `0.3654` n `240`; crypto_major avg `0.1983` n `8`; equity avg `0.6935` n `188`; fx avg `-0.019` n `6`; index avg `0.1212` n `27`; metal avg `0.1054` n `21`; unknown avg `9.4333` n `1188`
- 24h: commodity avg `0.5864` n `13`; crypto_alt avg `1.815` n `240`; crypto_major avg `3.1973` n `8`; equity avg `-1.7446` n `188`; fx avg `0.0431` n `6`; index avg `-0.0605` n `27`; metal avg `-0.1325` n `21`; unknown avg `5.079` n `1020`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1802`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1389`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0902`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0773`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.064`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0518`, n `668`, weak_sample_signal

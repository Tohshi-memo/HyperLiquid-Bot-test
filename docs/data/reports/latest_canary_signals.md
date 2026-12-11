# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T15:52:26.178501+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0246` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.1239` n `13`; crypto_alt avg `0.2269` n `240`; crypto_major avg `0.2435` n `8`; equity avg `0.1499` n `169`; fx avg `0.0053` n `6`; index avg `0.0154` n `27`; metal avg `-0.0509` n `21`; unknown avg `0.487` n `1273`
- 1h: commodity avg `0.1141` n `13`; crypto_alt avg `0.3675` n `240`; crypto_major avg `0.6542` n `8`; equity avg `0.4272` n `169`; fx avg `0.0015` n `6`; index avg `0.0432` n `27`; metal avg `-0.0999` n `21`; unknown avg `1.3669` n `1261`
- 4h: commodity avg `-0.2547` n `13`; crypto_alt avg `-0.3755` n `240`; crypto_major avg `-1.0149` n `8`; equity avg `-0.5244` n `169`; fx avg `-0.0605` n `6`; index avg `0.0097` n `27`; metal avg `-0.5214` n `21`; unknown avg `11.5484` n `1243`
- 24h: commodity avg `-1.26` n `13`; crypto_alt avg `-1.4737` n `240`; crypto_major avg `-2.8236` n `8`; equity avg `-1.8784` n `169`; fx avg `-0.0605` n `6`; index avg `-0.2207` n `27`; metal avg `-0.5673` n `21`; unknown avg `11.5018` n `1000`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1931`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1338`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.124`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1217`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1123`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1103`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1021`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal

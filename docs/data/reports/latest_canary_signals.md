# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T17:52:30.537761+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `5.57` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0265` n `13`; crypto_alt avg `-0.0067` n `240`; crypto_major avg `0.174` n `8`; equity avg `0.1666` n `169`; fx avg `0.002` n `6`; index avg `0.0151` n `27`; metal avg `0.0294` n `21`; unknown avg `5.4806` n `1270`
- 1h: commodity avg `0.06` n `13`; crypto_alt avg `-0.6983` n `240`; crypto_major avg `-0.4826` n `8`; equity avg `-0.2574` n `169`; fx avg `0.0092` n `6`; index avg `-0.0055` n `27`; metal avg `-0.0133` n `21`; unknown avg `5.031` n `1262`
- 4h: commodity avg `-0.0567` n `13`; crypto_alt avg `-0.2281` n `240`; crypto_major avg `0.2377` n `8`; equity avg `1.1526` n `169`; fx avg `-0.0294` n `6`; index avg `0.0673` n `27`; metal avg `0.0505` n `21`; unknown avg `3.0429` n `1242`
- 24h: commodity avg `-0.2424` n `13`; crypto_alt avg `0.0607` n `240`; crypto_major avg `3.8999` n `8`; equity avg `1.3786` n `169`; fx avg `0.1139` n `6`; index avg `0.1096` n `27`; metal avg `0.2781` n `21`; unknown avg `1.6246` n `1073`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1225`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1172`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1041`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0982`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0763`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0671`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0601`, n `668`, weak_sample_signal

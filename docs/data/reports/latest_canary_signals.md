# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T17:07:38.667833+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.1557` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0732` n `13`; crypto_alt avg `-0.0108` n `240`; crypto_major avg `0.1571` n `8`; equity avg `0.1009` n `169`; fx avg `0.0055` n `6`; index avg `0.0148` n `27`; metal avg `0.0549` n `21`; unknown avg `0.4155` n `1254`
- 1h: commodity avg `-0.2248` n `13`; crypto_alt avg `-0.9916` n `240`; crypto_major avg `-1.1379` n `8`; equity avg `-0.0498` n `169`; fx avg `0.009` n `6`; index avg `0.0178` n `27`; metal avg `0.0028` n `21`; unknown avg `2.6829` n `1248`
- 4h: commodity avg `-0.4022` n `13`; crypto_alt avg `-0.1699` n `240`; crypto_major avg `-0.5756` n `8`; equity avg `-0.731` n `169`; fx avg `0.03` n `6`; index avg `-0.0457` n `27`; metal avg `-0.0636` n `21`; unknown avg `0.8484` n `1240`
- 24h: commodity avg `-0.6295` n `13`; crypto_alt avg `-0.5507` n `240`; crypto_major avg `-1.2701` n `8`; equity avg `-3.5637` n `169`; fx avg `-0.0558` n `6`; index avg `-0.2813` n `27`; metal avg `-0.4376` n `21`; unknown avg `0.3867` n `1025`

## Correlations

- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1313`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1215`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1175`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1019`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0953`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal

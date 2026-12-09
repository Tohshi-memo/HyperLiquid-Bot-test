# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T03:22:33.378743+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.87` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.1273` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0412` n `13`; crypto_alt avg `0.0795` n `240`; crypto_major avg `0.0602` n `8`; equity avg `0.1381` n `169`; fx avg `-0.0017` n `6`; index avg `0.0255` n `27`; metal avg `0.0042` n `21`; unknown avg `7.9321` n `1270`
- 1h: commodity avg `-0.0874` n `13`; crypto_alt avg `-0.4406` n `240`; crypto_major avg `-0.5861` n `8`; equity avg `-0.4734` n `169`; fx avg `-0.0188` n `6`; index avg `-0.0204` n `27`; metal avg `0.1007` n `21`; unknown avg `1.374` n `1262`
- 4h: commodity avg `-0.0922` n `13`; crypto_alt avg `-1.0275` n `240`; crypto_major avg `-1.1633` n `8`; equity avg `-0.7215` n `169`; fx avg `0.0068` n `6`; index avg `-0.036` n `27`; metal avg `0.0894` n `21`; unknown avg `3.9084` n `1240`
- 24h: commodity avg `0.1896` n `13`; crypto_alt avg `-0.4318` n `240`; crypto_major avg `-0.1374` n `8`; equity avg `-1.305` n `169`; fx avg `0.0851` n `6`; index avg `0.0035` n `27`; metal avg `-0.2891` n `21`; unknown avg `0.8434` n `1080`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1469`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1203`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1172`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.1019`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0974`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0936`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0893`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0749`, n `668`, weak_sample_signal

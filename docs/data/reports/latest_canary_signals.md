# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T13:07:39.576502+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.33` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `2.0849` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.0615` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `1.9338` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0656` n `13`; crypto_alt avg `0.0935` n `240`; crypto_major avg `0.1176` n `8`; equity avg `0.1046` n `169`; fx avg `-0.0012` n `6`; index avg `-0.0068` n `27`; metal avg `-0.0708` n `21`; unknown avg `-0.1436` n `1260`
- 1h: commodity avg `0.0194` n `13`; crypto_alt avg `1.3717` n `240`; crypto_major avg `1.93` n `8`; equity avg `1.1548` n `169`; fx avg `0.0095` n `6`; index avg `0.082` n `27`; metal avg `-0.0038` n `21`; unknown avg `0.562` n `1250`
- 4h: commodity avg `-0.0072` n `13`; crypto_alt avg `0.7738` n `240`; crypto_major avg `2.0543` n `8`; equity avg `0.7734` n `169`; fx avg `0.0475` n `6`; index avg `0.0545` n `27`; metal avg `-0.0306` n `21`; unknown avg `21.0185` n `1240`
- 24h: commodity avg `-0.3426` n `13`; crypto_alt avg `-0.7744` n `240`; crypto_major avg `2.6844` n `8`; equity avg `-0.7251` n `169`; fx avg `0.1923` n `6`; index avg `-0.0561` n `27`; metal avg `0.0158` n `21`; unknown avg `-0.394` n `1078`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.185`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1315`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0891`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0778`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal

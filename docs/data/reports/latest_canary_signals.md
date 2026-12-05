# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T18:52:30.862321+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.11` - Polymarket crypto volume is unusually high.
- 1h_index_leads_crypto: score `1.6024` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_metal_divergence: score `-1.5848` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0102` n `13`; crypto_alt avg `0.3643` n `240`; crypto_major avg `0.4419` n `8`; equity avg `-0.0401` n `169`; fx avg `0.0` n `6`; index avg `-0.0058` n `27`; metal avg `0.0008` n `21`; unknown avg `3.283` n `1271`
- 1h: commodity avg `-0.0035` n `13`; crypto_alt avg `-1.4126` n `240`; crypto_major avg `-1.6248` n `8`; equity avg `-0.2847` n `169`; fx avg `0.0` n `6`; index avg `-0.0224` n `27`; metal avg `-0.04` n `21`; unknown avg `42.8211` n `1233`
- 4h: commodity avg `-0.0139` n `13`; crypto_alt avg `1.277` n `240`; crypto_major avg `1.184` n `8`; equity avg `0.2857` n `169`; fx avg `0.0264` n `6`; index avg `0.0319` n `27`; metal avg `-0.0186` n `21`; unknown avg `42.5558` n `1185`
- 24h: commodity avg `-0.2656` n `13`; crypto_alt avg `-9.4871` n `240`; crypto_major avg `-10.058` n `8`; equity avg `-1.5209` n `169`; fx avg `-0.0101` n `6`; index avg `-0.1121` n `27`; metal avg `-0.0756` n `21`; unknown avg `47.8597` n `1021`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1033`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1016`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0994`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0754`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0603`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0577`, n `668`, weak_sample_signal

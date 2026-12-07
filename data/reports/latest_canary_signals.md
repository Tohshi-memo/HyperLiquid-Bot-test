# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T15:07:28.660300+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.5465` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.5401` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0645` n `13`; crypto_alt avg `0.7646` n `240`; crypto_major avg `0.889` n `8`; equity avg `0.7962` n `169`; fx avg `-0.0017` n `6`; index avg `0.0753` n `27`; metal avg `0.0009` n `21`; unknown avg `1.5189` n `1252`
- 1h: commodity avg `-0.0776` n `13`; crypto_alt avg `0.4181` n `240`; crypto_major avg `0.6602` n `8`; equity avg `-0.2141` n `169`; fx avg `-0.0149` n `6`; index avg `-0.0111` n `27`; metal avg `0.0989` n `21`; unknown avg `131.4328` n `1254`
- 4h: commodity avg `-0.264` n `13`; crypto_alt avg `-0.7014` n `240`; crypto_major avg `-1.6494` n `8`; equity avg `-1.2815` n `169`; fx avg `-0.0283` n `6`; index avg `-0.1029` n `27`; metal avg `-0.1093` n `21`; unknown avg `0.2922` n `1240`
- 24h: commodity avg `-0.367` n `13`; crypto_alt avg `0.7239` n `240`; crypto_major avg `0.5939` n `8`; equity avg `-2.8877` n `169`; fx avg `-0.0832` n `6`; index avg `-0.1997` n `27`; metal avg `-0.253` n `21`; unknown avg `159.3631` n `1023`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1226`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1146`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1141`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.112`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0879`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal

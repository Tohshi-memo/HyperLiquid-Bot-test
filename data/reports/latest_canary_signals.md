# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T14:52:35.561309+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.6763` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.6239` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0127` n `13`; crypto_alt avg `-0.0047` n `240`; crypto_major avg `0.0296` n `8`; equity avg `-0.0604` n `198`; fx avg `0.0125` n `6`; index avg `-0.01` n `27`; metal avg `0.0029` n `21`; unknown avg `-0.4125` n `1374`
- 1h: commodity avg `-0.032` n `13`; crypto_alt avg `-0.4152` n `240`; crypto_major avg `-0.4572` n `8`; equity avg `-0.1768` n `198`; fx avg `0.0114` n `6`; index avg `-0.026` n `27`; metal avg `0.0102` n `21`; unknown avg `17.4082` n `1356`
- 4h: commodity avg `0.2216` n `13`; crypto_alt avg `-1.5309` n `240`; crypto_major avg `-1.6537` n `8`; equity avg `-0.2655` n `198`; fx avg `-0.0174` n `6`; index avg `-0.0298` n `27`; metal avg `0.0226` n `21`; unknown avg `2.9498` n `1336`
- 24h: commodity avg `0.0928` n `13`; crypto_alt avg `-0.4467` n `240`; crypto_major avg `0.0057` n `8`; equity avg `-0.5883` n `198`; fx avg `-0.0296` n `6`; index avg `-0.1055` n `27`; metal avg `0.0591` n `21`; unknown avg `9.4233` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1089`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0905`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.074`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0703`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0626`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0576`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T21:37:42.849108+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.6941` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.618` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0045` n `13`; crypto_alt avg `0.0729` n `240`; crypto_major avg `0.1458` n `8`; equity avg `0.0242` n `198`; fx avg `0.0028` n `6`; index avg `0.0006` n `27`; metal avg `0.0029` n `21`; unknown avg `0.01` n `1362`
- 1h: commodity avg `-0.0074` n `13`; crypto_alt avg `0.3104` n `240`; crypto_major avg `0.3977` n `8`; equity avg `0.0723` n `198`; fx avg `0.0001` n `6`; index avg `0.0087` n `27`; metal avg `0.0178` n `21`; unknown avg `3.0726` n `1204`
- 4h: commodity avg `-0.1968` n `13`; crypto_alt avg `-1.3026` n `240`; crypto_major avg `-1.6697` n `8`; equity avg `-0.512` n `198`; fx avg `-0.0147` n `6`; index avg `-0.0517` n `27`; metal avg `0.0244` n `21`; unknown avg `4.4977` n `1194`
- 24h: commodity avg `-0.581` n `13`; crypto_alt avg `1.535` n `240`; crypto_major avg `1.8589` n `8`; equity avg `0.2226` n `197`; fx avg `0.0601` n `6`; index avg `-0.0465` n `27`; metal avg `0.2734` n `21`; unknown avg `22.2602` n `1093`

## Correlations

- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1347`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1316`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1111`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1104`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0718`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0713`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0596`, n `668`, weak_sample_signal

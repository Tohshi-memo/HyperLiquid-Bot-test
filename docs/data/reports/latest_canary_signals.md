# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T20:37:28.850254+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `5.27` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `-1.8272` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.8053` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0409` n `13`; crypto_alt avg `0.016` n `240`; crypto_major avg `0.0965` n `8`; equity avg `0.165` n `169`; fx avg `0.0247` n `6`; index avg `0.0239` n `27`; metal avg `0.1285` n `21`; unknown avg `16.493` n `1264`
- 1h: commodity avg `-0.0535` n `13`; crypto_alt avg `0.0626` n `240`; crypto_major avg `0.2529` n `8`; equity avg `-0.5541` n `169`; fx avg `0.0539` n `6`; index avg `-0.0512` n `27`; metal avg `0.2213` n `21`; unknown avg `6.651` n `1232`
- 4h: commodity avg `-0.0942` n `13`; crypto_alt avg `-1.9818` n `240`; crypto_major avg `-1.9476` n `8`; equity avg `-1.3012` n `169`; fx avg `0.0095` n `6`; index avg `-0.1423` n `27`; metal avg `-0.1204` n `21`; unknown avg `5.5364` n `1232`
- 24h: commodity avg `-0.3267` n `13`; crypto_alt avg `-1.2856` n `240`; crypto_major avg `1.5926` n `8`; equity avg `0.2737` n `169`; fx avg `0.1021` n `6`; index avg `-0.0605` n `27`; metal avg `0.1092` n `21`; unknown avg `47.4903` n `1065`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1354`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1142`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0769`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0754`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0726`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0718`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0673`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0619`, n `668`, weak_sample_signal

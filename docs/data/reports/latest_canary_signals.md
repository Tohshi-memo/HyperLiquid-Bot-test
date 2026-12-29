# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T08:07:41.115193+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.5035` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.4684` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_index_leads_crypto: score `1.0067` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0122` n `13`; crypto_alt avg `-0.3447` n `240`; crypto_major avg `-0.5341` n `8`; equity avg `-0.0937` n `206`; fx avg `0.0038` n `6`; index avg `-0.0079` n `27`; metal avg `-0.0053` n `21`; unknown avg `0.9424` n `1342`
- 1h: commodity avg `-0.0634` n `13`; crypto_alt avg `-0.5636` n `240`; crypto_major avg `-1.0118` n `8`; equity avg `-0.1122` n `206`; fx avg `-0.0192` n `6`; index avg `-0.0051` n `27`; metal avg `-0.0461` n `21`; unknown avg `1.7201` n `1342`
- 4h: commodity avg `-0.0159` n `13`; crypto_alt avg `-0.8241` n `240`; crypto_major avg `-1.4537` n `8`; equity avg `-0.066` n `206`; fx avg `-0.05` n `6`; index avg `0.0147` n `27`; metal avg `0.0498` n `21`; unknown avg `62.6486` n `1310`
- 24h: commodity avg `-0.3004` n `13`; crypto_alt avg `1.2789` n `240`; crypto_major avg `0.4608` n `8`; equity avg `1.9313` n `206`; fx avg `-0.1294` n `6`; index avg `0.1925` n `27`; metal avg `0.4065` n `21`; unknown avg `6.0208` n `958`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1387`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.137`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1355`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1338`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1219`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0973`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0961`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0917`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0833`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T19:37:28.741017+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.7967` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.7597` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0109` n `13`; crypto_alt avg `-0.0496` n `240`; crypto_major avg `-0.1045` n `8`; equity avg `-0.0143` n `198`; fx avg `-0.0102` n `6`; index avg `-0.0017` n `27`; metal avg `-0.0004` n `21`; unknown avg `7.5834` n `1362`
- 1h: commodity avg `-0.02` n `13`; crypto_alt avg `-0.3493` n `240`; crypto_major avg `-0.3509` n `8`; equity avg `0.0228` n `198`; fx avg `-0.0222` n `6`; index avg `0.0044` n `27`; metal avg `0.0028` n `21`; unknown avg `6.5567` n `1350`
- 4h: commodity avg `-0.1302` n `13`; crypto_alt avg `-1.3399` n `240`; crypto_major avg `-1.8243` n `8`; equity avg `-0.5083` n `198`; fx avg `-0.0271` n `6`; index avg `-0.0646` n `27`; metal avg `-0.0276` n `21`; unknown avg `2.7324` n `1332`
- 24h: commodity avg `-0.546` n `13`; crypto_alt avg `1.3977` n `240`; crypto_major avg `1.2206` n `8`; equity avg `0.7868` n `197`; fx avg `0.0565` n `6`; index avg `0.0335` n `27`; metal avg `0.4187` n `21`; unknown avg `23.9689` n `1073`

## Correlations

- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1363`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1344`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1123`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1033`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0711`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0668`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0627`, n `668`, weak_sample_signal

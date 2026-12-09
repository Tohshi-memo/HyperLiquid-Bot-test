# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T20:22:28.609228+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `5.37` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `-2.2846` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.2194` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.1322` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.1269` n `13`; crypto_alt avg `-1.2025` n `240`; crypto_major avg `-1.3588` n `8`; equity avg `-1.4489` n `169`; fx avg `-0.0084` n `6`; index avg `-0.1602` n `27`; metal avg `-0.3297` n `21`; unknown avg `4.9668` n `1260`
- 1h: commodity avg `-0.1234` n `13`; crypto_alt avg `-0.4266` n `240`; crypto_major avg `-0.299` n `8`; equity avg `-0.5197` n `169`; fx avg `0.0459` n `6`; index avg `-0.055` n `27`; metal avg `0.1745` n `21`; unknown avg `17.2896` n `1238`
- 4h: commodity avg `-0.1172` n `13`; crypto_alt avg `-2.1503` n `240`; crypto_major avg `-2.4018` n `8`; equity avg `-1.6335` n `169`; fx avg `-0.0174` n `6`; index avg `-0.1824` n `27`; metal avg `-0.2696` n `21`; unknown avg `4.9361` n `1242`
- 24h: commodity avg `-0.3471` n `13`; crypto_alt avg `-1.3623` n `240`; crypto_major avg `1.3322` n `8`; equity avg `0.1486` n `169`; fx avg `0.0758` n `6`; index avg `-0.0776` n `27`; metal avg `-0.0006` n `21`; unknown avg `1.1926` n `1071`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1341`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1125`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0986`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0757`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.072`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.067`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0644`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0639`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0531`, n `668`, weak_sample_signal

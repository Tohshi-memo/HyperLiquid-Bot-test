# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T17:37:32.767369+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `3.8052` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `3.6702` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_index_leads_crypto: score `1.3402` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.1043` n `13`; crypto_alt avg `-0.4082` n `240`; crypto_major avg `-0.6212` n `8`; equity avg `-0.068` n `169`; fx avg `-0.018` n `6`; index avg `0.0055` n `27`; metal avg `0.0241` n `21`; unknown avg `0.0456` n `1259`
- 1h: commodity avg `-0.1305` n `13`; crypto_alt avg `-0.9449` n `240`; crypto_major avg `-1.3341` n `8`; equity avg `0.0914` n `169`; fx avg `-0.0299` n `6`; index avg `0.0061` n `27`; metal avg `0.0269` n `21`; unknown avg `-0.16` n `1239`
- 4h: commodity avg `0.0992` n `13`; crypto_alt avg `1.9628` n `240`; crypto_major avg `3.7694` n `8`; equity avg `3.2754` n `169`; fx avg `-0.0072` n `6`; index avg `0.2637` n `27`; metal avg `-0.0358` n `21`; unknown avg `11.8058` n `1225`
- 24h: commodity avg `-0.2168` n `13`; crypto_alt avg `-3.2513` n `240`; crypto_major avg `-5.4422` n `8`; equity avg `2.6759` n `169`; fx avg `-0.1873` n `6`; index avg `0.2249` n `27`; metal avg `0.6015` n `21`; unknown avg `164.3916` n `994`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1203`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0886`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0612`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0528`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0496`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0493`, n `668`, weak_sample_signal

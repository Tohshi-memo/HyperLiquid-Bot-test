# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T20:07:28.931199+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.0287` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-3.0057` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.8506` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.7465` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.4083` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0328` n `13`; crypto_alt avg `-0.9462` n `240`; crypto_major avg `-1.1774` n `8`; equity avg `-0.7744` n `169`; fx avg `0.0004` n `6`; index avg `-0.0711` n `27`; metal avg `-0.048` n `21`; unknown avg `0.8984` n `1237`
- 1h: commodity avg `-0.1141` n `13`; crypto_alt avg `-1.0404` n `240`; crypto_major avg `-1.4534` n `8`; equity avg `-0.5991` n `169`; fx avg `-0.0005` n `6`; index avg `-0.0451` n `27`; metal avg `0.0006` n `21`; unknown avg `-0.4338` n `1241`
- 4h: commodity avg `0.1088` n `13`; crypto_alt avg `-2.1211` n `240`; crypto_major avg `-2.8969` n `8`; equity avg `-0.1504` n `169`; fx avg `-0.0215` n `6`; index avg `-0.0463` n `27`; metal avg `0.1318` n `21`; unknown avg `4.4021` n `1231`
- 24h: commodity avg `-0.8308` n `13`; crypto_alt avg `-3.6618` n `240`; crypto_major avg `-4.0598` n `8`; equity avg `-3.4638` n `169`; fx avg `0.0185` n `6`; index avg `-0.4442` n `27`; metal avg `0.1084` n `21`; unknown avg `12.0313` n `1087`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.114`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1071`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1034`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0917`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0886`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0774`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal

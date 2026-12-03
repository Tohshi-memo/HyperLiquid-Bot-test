# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T19:52:40.440149+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.1911` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-3.1358` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `3.121` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-3.1022` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `-0.0032` n `13`; crypto_alt avg `0.4205` n `240`; crypto_major avg `0.4218` n `8`; equity avg `-0.0411` n `169`; fx avg `0.0011` n `6`; index avg `-0.0056` n `27`; metal avg `0.0224` n `21`; unknown avg `4.1047` n `1267`
- 1h: commodity avg `-0.234` n `13`; crypto_alt avg `-0.7403` n `240`; crypto_major avg `-0.8557` n `8`; equity avg `-0.3508` n `169`; fx avg `-0.0092` n `6`; index avg `-0.0184` n `27`; metal avg `0.0517` n `21`; unknown avg `0.6527` n `1255`
- 4h: commodity avg `0.0247` n `13`; crypto_alt avg `-3.0126` n `240`; crypto_major avg `-3.0775` n `8`; equity avg `0.0583` n `169`; fx avg `-0.0287` n `6`; index avg `0.0435` n `27`; metal avg `0.1136` n `21`; unknown avg `134.992` n `1229`
- 24h: commodity avg `-0.4672` n `13`; crypto_alt avg `-4.4979` n `240`; crypto_major avg `-7.8105` n `8`; equity avg `1.5628` n `169`; fx avg `-0.1686` n `6`; index avg `0.1643` n `27`; metal avg `0.579` n `21`; unknown avg `1.2758` n `1000`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0705`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0633`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0633`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0574`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `0.0477`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0458`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.043`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0416`, n `668`, weak_sample_signal

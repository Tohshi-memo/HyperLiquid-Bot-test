# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T02:52:27.711013+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.0397` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `1.9215` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.7805` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `1.5972` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0317` n `13`; crypto_alt avg `-0.2679` n `240`; crypto_major avg `-0.0977` n `8`; equity avg `-0.5834` n `169`; fx avg `0.0055` n `6`; index avg `-0.0589` n `27`; metal avg `-0.1054` n `21`; unknown avg `0.8827` n `1267`
- 1h: commodity avg `-0.1872` n `13`; crypto_alt avg `-1.0864` n `240`; crypto_major avg `-1.1548` n `8`; equity avg `-2.752` n `169`; fx avg `0.0023` n `6`; index avg `-0.275` n `27`; metal avg `-0.4036` n `21`; unknown avg `329.1813` n `1253`
- 4h: commodity avg `-0.146` n `13`; crypto_alt avg `-2.1777` n `240`; crypto_major avg `-2.1857` n `8`; equity avg `-2.26` n `169`; fx avg `-0.0188` n `6`; index avg `-0.2642` n `27`; metal avg `-0.4052` n `21`; unknown avg `27.5225` n `1229`
- 24h: commodity avg `-0.4184` n `13`; crypto_alt avg `-3.9999` n `240`; crypto_major avg `-5.222` n `8`; equity avg `-0.1974` n `169`; fx avg `-0.0537` n `6`; index avg `-0.1119` n `27`; metal avg `-0.3512` n `21`; unknown avg `413.5595` n `1016`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0884`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0881`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0673`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0629`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0574`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0553`, n `668`, weak_sample_signal

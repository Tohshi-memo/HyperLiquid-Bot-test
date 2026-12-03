# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T06:07:36.404736+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `3.9715` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-3.9171` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-3.8433` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-3.602` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_metal_divergence: score `-2.926` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_commodity_crypto_divergence: score `-2.9172` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_index_leads_crypto: score `2.9119` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_equity_divergence: score `-2.2171` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0536` n `13`; crypto_alt avg `-0.7221` n `240`; crypto_major avg `-0.7451` n `8`; equity avg `-0.3118` n `168`; fx avg `-0.0066` n `6`; index avg `-0.0528` n `27`; metal avg `-0.0634` n `21`; unknown avg `0.1094` n `1219`
- 1h: commodity avg `-0.0685` n `13`; crypto_alt avg `-2.6651` n `240`; crypto_major avg `-2.9857` n `8`; equity avg `-0.7686` n `168`; fx avg `0.0042` n `6`; index avg `-0.0738` n `27`; metal avg `-0.0597` n `21`; unknown avg `61.641` n `1223`
- 4h: commodity avg `-0.1621` n `13`; crypto_alt avg `-2.9754` n `240`; crypto_major avg `-4.0054` n `8`; equity avg `-0.4034` n `168`; fx avg `-0.0575` n `6`; index avg `-0.0339` n `27`; metal avg `-0.0883` n `21`; unknown avg `0.3168` n `1197`
- 24h: commodity avg `-0.2648` n `13`; crypto_alt avg `-3.0546` n `240`; crypto_major avg `-5.2598` n `8`; equity avg `2.1186` n `168`; fx avg `-0.1932` n `6`; index avg `0.1923` n `27`; metal avg `0.9114` n `21`; unknown avg `237.3315` n `964`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1037`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0759`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0583`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0562`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0494`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0481`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0429`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0424`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0421`, n `668`, weak_sample_signal

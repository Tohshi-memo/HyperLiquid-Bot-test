# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T15:52:27.746442+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.7567` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.6662` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0` n `5`; crypto_alt avg `-0.0231` n `240`; crypto_major avg `0.0024` n `8`; equity avg `0.0159` n `70`; fx avg `0.0` n `1`; index avg `0.0` n `20`; metal avg `0.0009` n `15`; unknown avg `-0.155` n `1363`
- 1h: commodity avg `-0.0297` n `13`; crypto_alt avg `-0.409` n `240`; crypto_major avg `-0.3825` n `8`; equity avg `-0.0671` n `198`; fx avg `-0.0033` n `6`; index avg `-0.0051` n `27`; metal avg `0.0278` n `21`; unknown avg `3.094` n `1354`
- 4h: commodity avg `0.1776` n `13`; crypto_alt avg `-1.6106` n `240`; crypto_major avg `-1.7138` n `8`; equity avg `-0.3597` n `198`; fx avg `-0.0158` n `6`; index avg `-0.0476` n `27`; metal avg `0.0429` n `21`; unknown avg `10.1707` n `1340`
- 24h: commodity avg `0.0281` n `13`; crypto_alt avg `-1.168` n `240`; crypto_major avg `-0.7915` n `8`; equity avg `-0.7451` n `198`; fx avg `-0.0501` n `6`; index avg `-0.1227` n `27`; metal avg `0.1004` n `21`; unknown avg `10.091` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1061`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0726`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0577`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal

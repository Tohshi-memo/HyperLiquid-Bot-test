# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T18:52:32.635684+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_metal_divergence: score `-1.7032` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.6324` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_index_leads_crypto: score `1.3451` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0101` n `13`; crypto_alt avg `-0.15` n `240`; crypto_major avg `-0.2025` n `8`; equity avg `0.0529` n `198`; fx avg `-0.0125` n `6`; index avg `0.0047` n `27`; metal avg `-0.0035` n `21`; unknown avg `-0.5324` n `1366`
- 1h: commodity avg `-0.0011` n `13`; crypto_alt avg `-1.1317` n `240`; crypto_major avg `-1.6549` n `8`; equity avg `-0.3694` n `198`; fx avg `-0.0004` n `6`; index avg `-0.0225` n `27`; metal avg `0.0483` n `21`; unknown avg `7.3685` n `1346`
- 4h: commodity avg `0.0051` n `13`; crypto_alt avg `-0.9892` n `240`; crypto_major avg `-1.398` n `8`; equity avg `-0.4616` n `198`; fx avg `0.0081` n `6`; index avg `-0.0529` n `27`; metal avg `-0.0044` n `21`; unknown avg `3.4293` n `1334`
- 24h: commodity avg `-0.4021` n `13`; crypto_alt avg `1.412` n `240`; crypto_major avg `1.3874` n `8`; equity avg `1.0003` n `197`; fx avg `0.0794` n `6`; index avg `0.0539` n `27`; metal avg `0.4279` n `21`; unknown avg `23.8825` n `1071`

## Correlations

- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1384`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1351`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1141`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.102`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0705`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0676`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0671`, n `668`, weak_sample_signal

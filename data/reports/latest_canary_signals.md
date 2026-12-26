# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T04:37:36.632519+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.6757` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.6624` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0066` n `13`; crypto_alt avg `0.293` n `240`; crypto_major avg `0.3339` n `8`; equity avg `0.0373` n `198`; fx avg `0.0001` n `6`; index avg `0.0016` n `27`; metal avg `0.0037` n `21`; unknown avg `0.2963` n `1370`
- 1h: commodity avg `-0.0024` n `13`; crypto_alt avg `-0.6468` n `240`; crypto_major avg `-0.8488` n `8`; equity avg `-0.0937` n `198`; fx avg `-0.0005` n `6`; index avg `-0.0108` n `27`; metal avg `-0.0056` n `21`; unknown avg `2.1142` n `1344`
- 4h: commodity avg `-0.0631` n `13`; crypto_alt avg `-0.7808` n `240`; crypto_major avg `-1.6789` n `8`; equity avg `-0.2051` n `198`; fx avg `0.0125` n `6`; index avg `-0.0165` n `27`; metal avg `-0.0032` n `21`; unknown avg `5.9451` n `1332`
- 24h: commodity avg `0.1085` n `13`; crypto_alt avg `-0.4312` n `240`; crypto_major avg `-1.2675` n `8`; equity avg `-0.3505` n `198`; fx avg `0.024` n `6`; index avg `-0.0495` n `27`; metal avg `0.0396` n `21`; unknown avg `302.5428` n `1068`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.115`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.089`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0884`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0726`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal

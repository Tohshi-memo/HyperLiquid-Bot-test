# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T00:07:42.693142+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.54` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `-4.1749` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-3.4635` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `3.392` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.4933` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0278` n `13`; crypto_alt avg `-0.388` n `240`; crypto_major avg `-0.335` n `8`; equity avg `-0.2358` n `212`; fx avg `0.0039` n `6`; index avg `-0.0288` n `27`; metal avg `-0.026` n `21`; unknown avg `0.5545` n `1455`
- 1h: commodity avg `-0.0292` n `13`; crypto_alt avg `-0.3104` n `240`; crypto_major avg `-0.3618` n `8`; equity avg `-0.2074` n `212`; fx avg `0.0079` n `6`; index avg `-0.0486` n `27`; metal avg `-0.015` n `21`; unknown avg `1.9027` n `1453`
- 4h: commodity avg `0.6171` n `13`; crypto_alt avg `-3.3432` n `240`; crypto_major avg `-3.5578` n `8`; equity avg `-1.0645` n `212`; fx avg `-0.0219` n `6`; index avg `-0.1658` n `27`; metal avg `-0.0943` n `21`; unknown avg `1.7543` n `1231`
- 24h: commodity avg `0.7115` n `13`; crypto_alt avg `-1.9717` n `240`; crypto_major avg `-2.6967` n `8`; equity avg `-0.8898` n `212`; fx avg `-0.0032` n `6`; index avg `-0.15` n `27`; metal avg `-0.1056` n `21`; unknown avg `1.2477` n `1107`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1277`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1262`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1252`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1237`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.115`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1104`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1102`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1095`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0957`, n `668`, weak_sample_signal

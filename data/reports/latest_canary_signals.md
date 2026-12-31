# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T16:07:28.601497+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.6025` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.4292` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.2355` - Index perps are stronger than crypto majors; possible risk-on canary.
- polymarket_volume_spike: score `2.15` - Polymarket crypto volume is unusually high.
- 1h_index_leads_crypto: score `1.6083` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0456` n `13`; crypto_alt avg `-0.4577` n `240`; crypto_major avg `-0.7441` n `8`; equity avg `-0.1485` n `209`; fx avg `0.0036` n `6`; index avg `-0.0184` n `27`; metal avg `-0.1139` n `21`; unknown avg `2.5067` n `1459`
- 1h: commodity avg `0.0631` n `13`; crypto_alt avg `-1.5437` n `240`; crypto_major avg `-1.7158` n `8`; equity avg `-0.789` n `209`; fx avg `-0.0001` n `6`; index avg `-0.1075` n `27`; metal avg `-0.2928` n `21`; unknown avg `6.2873` n `1461`
- 4h: commodity avg `0.1163` n `13`; crypto_alt avg `-2.4429` n `240`; crypto_major avg `-2.3129` n `8`; equity avg `-0.8546` n `209`; fx avg `-0.043` n `6`; index avg `-0.0774` n `27`; metal avg `0.2896` n `21`; unknown avg `6.1681` n `1463`
- 24h: commodity avg `1.0455` n `13`; crypto_alt avg `-0.5738` n `240`; crypto_major avg `1.1218` n `8`; equity avg `-1.2197` n `209`; fx avg `-0.123` n `6`; index avg `-0.1592` n `27`; metal avg `1.2897` n `21`; unknown avg `15.8823` n `1090`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1391`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1343`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1267`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1215`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1215`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1071`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1044`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1041`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0936`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T17:37:31.934088+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.6217` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-3.0651` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `3.0008` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.1343` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.007` n `13`; crypto_alt avg `-0.6171` n `240`; crypto_major avg `-0.6475` n `8`; equity avg `-0.3636` n `169`; fx avg `0.0007` n `6`; index avg `-0.0458` n `27`; metal avg `-0.0545` n `21`; unknown avg `0.7849` n `1265`
- 1h: commodity avg `-0.0842` n `13`; crypto_alt avg `-0.3047` n `240`; crypto_major avg `-0.4804` n `8`; equity avg `-0.1123` n `169`; fx avg `-0.0081` n `6`; index avg `-0.041` n `27`; metal avg `0.1185` n `21`; unknown avg `2.8729` n `1255`
- 4h: commodity avg `-0.0345` n `13`; crypto_alt avg `-2.9384` n `240`; crypto_major avg `-3.0996` n `8`; equity avg `-0.9653` n `169`; fx avg `0.0046` n `6`; index avg `-0.0988` n `27`; metal avg `0.5221` n `21`; unknown avg `6.3956` n `1235`
- 24h: commodity avg `-0.8511` n `13`; crypto_alt avg `-4.1697` n `240`; crypto_major avg `-4.3428` n `8`; equity avg `-3.4857` n `169`; fx avg `0.0335` n `6`; index avg `-0.4266` n `27`; metal avg `0.0802` n `21`; unknown avg `157.6499` n `1091`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.113`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0979`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0965`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0893`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0887`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal

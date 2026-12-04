# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T18:22:32.256971+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.5131` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `3.1359` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-3.1261` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-2.8701` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.1393` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0106` n `13`; crypto_alt avg `0.1835` n `240`; crypto_major avg `-0.1479` n `8`; equity avg `0.1651` n `169`; fx avg `0.0035` n `6`; index avg `0.017` n `27`; metal avg `-0.0165` n `21`; unknown avg `1.2837` n `1267`
- 1h: commodity avg `-0.0406` n `13`; crypto_alt avg `-0.7242` n `240`; crypto_major avg `-1.2102` n `8`; equity avg `-0.5241` n `169`; fx avg `-0.0126` n `6`; index avg `-0.0709` n `27`; metal avg `-0.1108` n `21`; unknown avg `43.9837` n `1249`
- 4h: commodity avg `-0.0594` n `13`; crypto_alt avg `-2.6614` n `240`; crypto_major avg `-3.1855` n `8`; equity avg `-0.3154` n `169`; fx avg `0.0211` n `6`; index avg `-0.0496` n `27`; metal avg `0.3276` n `21`; unknown avg `173.17` n `1237`
- 24h: commodity avg `-0.9592` n `13`; crypto_alt avg `-2.4491` n `240`; crypto_major avg `-2.8915` n `8`; equity avg `-3.1582` n `169`; fx avg `0.0092` n `6`; index avg `-0.4125` n `27`; metal avg `0.0649` n `21`; unknown avg `12.3356` n `1093`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1171`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0973`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0954`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0906`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0895`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal

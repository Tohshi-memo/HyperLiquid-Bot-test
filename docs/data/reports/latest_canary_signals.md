# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T17:22:32.545282+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.187` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.9749` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.8239` - Index perps are stronger than crypto majors; possible risk-on canary.
- polymarket_volume_spike: score `2.18` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `-2.0516` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0286` n `13`; crypto_alt avg `0.263` n `240`; crypto_major avg `0.1211` n `8`; equity avg `-0.0998` n `212`; fx avg `0.0084` n `6`; index avg `-0.0205` n `27`; metal avg `-0.0613` n `21`; unknown avg `3.8357` n `1502`
- 1h: commodity avg `-0.1384` n `13`; crypto_alt avg `-0.2095` n `240`; crypto_major avg `-0.2616` n `8`; equity avg `-0.2218` n `212`; fx avg `-0.0134` n `6`; index avg `-0.0387` n `27`; metal avg `0.0019` n `21`; unknown avg `3.2216` n `1474`
- 4h: commodity avg `0.0501` n `13`; crypto_alt avg `-2.7187` n `240`; crypto_major avg `-2.9248` n `8`; equity avg `-0.8732` n `212`; fx avg `-0.0161` n `6`; index avg `-0.1009` n `27`; metal avg `0.2622` n `21`; unknown avg `10.4285` n `1456`
- 24h: commodity avg `0.9615` n `13`; crypto_alt avg `-0.3527` n `240`; crypto_major avg `0.9957` n `8`; equity avg `-1.5839` n `212`; fx avg `-0.1248` n `6`; index avg `-0.1975` n `27`; metal avg `1.391` n `21`; unknown avg `1.6702` n `1077`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1383`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1309`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1302`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1245`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.124`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1095`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1079`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1054`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1002`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal

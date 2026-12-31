# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T16:37:29.817009+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.4291` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-3.1342` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `3.0446` - Index perps are stronger than crypto majors; possible risk-on canary.
- polymarket_volume_spike: score `2.25` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `-2.0923` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.4454` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0962` n `13`; crypto_alt avg `-0.2312` n `240`; crypto_major avg `-0.3099` n `8`; equity avg `-0.1306` n `212`; fx avg `-0.0211` n `6`; index avg `-0.0098` n `27`; metal avg `0.0255` n `21`; unknown avg `0.8032` n `1506`
- 1h: commodity avg `0.019` n `13`; crypto_alt avg `-0.934` n `240`; crypto_major avg `-1.4937` n `8`; equity avg `-0.3705` n `212`; fx avg `-0.0288` n `6`; index avg `-0.0483` n `27`; metal avg `-0.1417` n `21`; unknown avg `6.4209` n `1458`
- 4h: commodity avg `-0.0125` n `13`; crypto_alt avg `-2.9066` n `240`; crypto_major avg `-3.1467` n `8`; equity avg `-1.0544` n `212`; fx avg `-0.0585` n `6`; index avg `-0.1021` n `27`; metal avg `0.2824` n `21`; unknown avg `9.2863` n `1460`
- 24h: commodity avg `1.0444` n `13`; crypto_alt avg `-0.7542` n `240`; crypto_major avg `0.6629` n `8`; equity avg `-1.2399` n `212`; fx avg `-0.1406` n `6`; index avg `-0.1616` n `27`; metal avg `1.3683` n `21`; unknown avg `1.639` n `1075`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1456`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1349`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1329`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1291`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1257`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1057`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1034`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0946`, n `668`, weak_sample_signal

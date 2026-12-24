# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T19:52:28.767984+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.1727` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.0909` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.0788` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-1.5494` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.018` n `13`; crypto_alt avg `-0.162` n `240`; crypto_major avg `-0.2105` n `8`; equity avg `-0.0288` n `198`; fx avg `0.0064` n `6`; index avg `-0.0021` n `27`; metal avg `-0.0011` n `21`; unknown avg `-0.1377` n `1370`
- 1h: commodity avg `-0.0481` n `13`; crypto_alt avg `-0.3615` n `240`; crypto_major avg `-0.3593` n `8`; equity avg `-0.0585` n `198`; fx avg `-0.0033` n `6`; index avg `-0.0024` n `27`; metal avg `0.0052` n `21`; unknown avg `0.5275` n `1348`
- 4h: commodity avg `-0.0796` n `13`; crypto_alt avg `-1.6598` n `240`; crypto_major avg `-2.1584` n `8`; equity avg `-0.609` n `198`; fx avg `-0.0124` n `6`; index avg `-0.0675` n `27`; metal avg `0.0143` n `21`; unknown avg `6.7101` n `1336`
- 24h: commodity avg `-0.5654` n `13`; crypto_alt avg `1.0529` n `240`; crypto_major avg `0.9944` n `8`; equity avg `0.741` n `197`; fx avg `0.0687` n `6`; index avg `0.0289` n `27`; metal avg `0.4028` n `21`; unknown avg `23.2031` n `1073`

## Correlations

- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1366`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1336`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1124`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1053`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0715`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0647`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0634`, n `668`, weak_sample_signal

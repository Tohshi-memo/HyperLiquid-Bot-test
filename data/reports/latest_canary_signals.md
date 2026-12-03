# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T07:07:31.805306+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-3.6751` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-3.4932` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `3.4394` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-3.3659` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `-0.0419` n `13`; crypto_alt avg `-0.1434` n `240`; crypto_major avg `-0.2332` n `8`; equity avg `-0.1734` n `168`; fx avg `0.0005` n `6`; index avg `-0.035` n `27`; metal avg `-0.0598` n `21`; unknown avg `0.3126` n `1245`
- 1h: commodity avg `0.001` n `13`; crypto_alt avg `0.3186` n `240`; crypto_major avg `0.2314` n `8`; equity avg `0.5191` n `168`; fx avg `0.0483` n `6`; index avg `0.035` n `27`; metal avg `0.2602` n `21`; unknown avg `0.6031` n `1239`
- 4h: commodity avg `-0.0767` n `13`; crypto_alt avg `-2.6254` n `240`; crypto_major avg `-3.4426` n `8`; equity avg `0.2325` n `168`; fx avg `0.0327` n `6`; index avg `-0.0032` n `27`; metal avg `0.0506` n `21`; unknown avg `0.2585` n `1197`
- 24h: commodity avg `-0.2221` n `13`; crypto_alt avg `-2.7089` n `240`; crypto_major avg `-4.8591` n `8`; equity avg `2.7164` n `168`; fx avg `-0.1579` n `6`; index avg `0.2129` n `27`; metal avg `1.1709` n `21`; unknown avg `230.2434` n `965`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0589`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0571`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0495`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0494`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0494`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0463`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0433`, n `668`, weak_sample_signal

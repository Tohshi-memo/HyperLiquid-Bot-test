# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T11:07:25.570231+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.23` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.806` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.7972` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.6938` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_metal_divergence: score `-1.6799` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0185` n `13`; crypto_alt avg `0.0065` n `240`; crypto_major avg `0.1597` n `8`; equity avg `0.0872` n `169`; fx avg `-0.0006` n `6`; index avg `0.014` n `27`; metal avg `0.0156` n `21`; unknown avg `0.4989` n `1251`
- 1h: commodity avg `-0.0125` n `13`; crypto_alt avg `-1.2172` n `240`; crypto_major avg `-1.7047` n `8`; equity avg `-0.3454` n `169`; fx avg `0.0029` n `6`; index avg `-0.0109` n `27`; metal avg `-0.0248` n `21`; unknown avg `0.0826` n `1219`
- 4h: commodity avg `0.0131` n `13`; crypto_alt avg `-1.2341` n `240`; crypto_major avg `-1.8272` n `8`; equity avg `-0.4789` n `169`; fx avg `-0.0236` n `6`; index avg `-0.0212` n `27`; metal avg `-0.03` n `21`; unknown avg `3.2208` n `1183`
- 24h: commodity avg `-0.3923` n `13`; crypto_alt avg `-11.2717` n `240`; crypto_major avg `-11.2576` n `8`; equity avg `-1.8874` n `169`; fx avg `0.0182` n `6`; index avg `-0.1761` n `27`; metal avg `0.9786` n `21`; unknown avg `1.9512` n `1055`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.111`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1086`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.105`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.08`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.078`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal

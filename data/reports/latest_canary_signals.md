# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T09:37:47.383803+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.4291` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-3.3003` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `3.2934` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.8101` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_metal_divergence: score `-1.629` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.5086` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0779` n `13`; crypto_alt avg `-0.9026` n `240`; crypto_major avg `-0.8934` n `8`; equity avg `-0.1671` n `168`; fx avg `-0.0077` n `6`; index avg `0.004` n `27`; metal avg `0.044` n `21`; unknown avg `0.144` n `1265`
- 1h: commodity avg `-0.0514` n `13`; crypto_alt avg `-1.2084` n `240`; crypto_major avg `-1.5466` n `8`; equity avg `-0.5504` n `168`; fx avg `-0.0209` n `6`; index avg `-0.038` n `27`; metal avg `0.0824` n `21`; unknown avg `161.4717` n `1247`
- 4h: commodity avg `-0.099` n `13`; crypto_alt avg `-2.8184` n `240`; crypto_major avg `-3.3993` n `8`; equity avg `-0.5892` n `168`; fx avg `-0.0116` n `6`; index avg `-0.1059` n `27`; metal avg `0.0298` n `21`; unknown avg `0.2651` n `1169`
- 24h: commodity avg `-0.485` n `13`; crypto_alt avg `-4.5595` n `240`; crypto_major avg `-6.8569` n `8`; equity avg `2.0987` n `168`; fx avg `-0.2741` n `6`; index avg `0.1542` n `27`; metal avg `0.7846` n `21`; unknown avg `286.5788` n `965`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.111`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0882`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0608`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0594`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0548`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0519`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.048`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0465`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0462`, n `668`, weak_sample_signal

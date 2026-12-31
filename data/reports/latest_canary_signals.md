# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T18:37:30.486179+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-3.096` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.7655` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.6498` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- polymarket_volume_spike: score `2.16` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `-1.7945` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0335` n `13`; crypto_alt avg `-0.033` n `240`; crypto_major avg `-0.0997` n `8`; equity avg `0.1049` n `212`; fx avg `0.0097` n `6`; index avg `0.0125` n `27`; metal avg `-0.0261` n `21`; unknown avg `1.3317` n `1502`
- 1h: commodity avg `0.0346` n `13`; crypto_alt avg `0.2488` n `240`; crypto_major avg `0.0439` n `8`; equity avg `0.141` n `212`; fx avg `0.0093` n `6`; index avg `0.0215` n `27`; metal avg `0.1129` n `21`; unknown avg `5.9594` n `1478`
- 4h: commodity avg `0.1901` n `13`; crypto_alt avg `-2.3427` n `240`; crypto_major avg `-2.9059` n `8`; equity avg `-1.1114` n `212`; fx avg `-0.0122` n `6`; index avg `-0.1404` n `27`; metal avg `-0.2561` n `21`; unknown avg `14.7515` n `1456`
- 24h: commodity avg `1.0397` n `13`; crypto_alt avg `0.0895` n `240`; crypto_major avg `1.3625` n `8`; equity avg `-1.3762` n `212`; fx avg `-0.1343` n `6`; index avg `-0.1659` n `27`; metal avg `1.4222` n `21`; unknown avg `2.616` n `1077`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1358`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1321`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1299`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1269`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1214`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1109`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1102`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1073`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0987`, n `668`, weak_sample_signal

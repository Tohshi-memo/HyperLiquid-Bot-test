# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T15:37:27.771975+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.199` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.1811` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.1217` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.519` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0451` n `13`; crypto_alt avg `-0.0821` n `240`; crypto_major avg `-0.1641` n `8`; equity avg `-0.1088` n `169`; fx avg `0.0051` n `6`; index avg `-0.0268` n `27`; metal avg `-0.0836` n `21`; unknown avg `39.2003` n `1268`
- 1h: commodity avg `0.0542` n `13`; crypto_alt avg `-1.2295` n `240`; crypto_major avg `-1.5996` n `8`; equity avg `-0.9058` n `169`; fx avg `-0.0131` n `6`; index avg `-0.0806` n `27`; metal avg `-0.2266` n `21`; unknown avg `0.9045` n `1258`
- 4h: commodity avg `-0.1472` n `13`; crypto_alt avg `-1.5166` n `240`; crypto_major avg `-2.3283` n `8`; equity avg `-1.8303` n `169`; fx avg `0.0133` n `6`; index avg `-0.1293` n `27`; metal avg `-0.2066` n `21`; unknown avg `1.724` n `1240`
- 24h: commodity avg `-0.419` n `13`; crypto_alt avg `-0.1895` n `240`; crypto_major avg `-2.8159` n `8`; equity avg `2.5448` n `169`; fx avg `0.088` n `6`; index avg `0.0197` n `27`; metal avg `-0.1877` n `21`; unknown avg `10.2095` n `1132`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1343`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1087`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0993`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal

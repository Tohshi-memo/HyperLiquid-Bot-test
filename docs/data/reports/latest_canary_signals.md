# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T20:52:33.164521+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.2018` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.1216` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.1211` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.5595` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0072` n `13`; crypto_alt avg `0.2541` n `240`; crypto_major avg `0.2252` n `8`; equity avg `0.0156` n `198`; fx avg `0.001` n `6`; index avg `-0.0019` n `27`; metal avg `0.0075` n `21`; unknown avg `-0.0646` n `1366`
- 1h: commodity avg `0.0026` n `13`; crypto_alt avg `0.2164` n `240`; crypto_major avg `0.2965` n `8`; equity avg `0.0375` n `198`; fx avg `-0.0082` n `6`; index avg `-0.0074` n `27`; metal avg `-0.0128` n `21`; unknown avg `2.2696` n `1338`
- 4h: commodity avg `-0.0759` n `13`; crypto_alt avg `-1.58` n `240`; crypto_major avg `-2.1975` n `8`; equity avg `-0.638` n `198`; fx avg `-0.0068` n `6`; index avg `-0.0764` n `27`; metal avg `0.0043` n `21`; unknown avg `8.7726` n `1336`
- 24h: commodity avg `-0.6177` n `13`; crypto_alt avg `1.2082` n `240`; crypto_major avg `1.4165` n `8`; equity avg `0.5095` n `197`; fx avg `0.0474` n `6`; index avg `-0.0235` n `27`; metal avg `0.295` n `21`; unknown avg `22.6646` n `1073`

## Correlations

- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1381`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1324`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1092`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0718`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0715`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0632`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0617`, n `668`, weak_sample_signal

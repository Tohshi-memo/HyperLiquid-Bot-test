# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T16:07:38.066403+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.681` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0051` n `13`; crypto_alt avg `-0.0846` n `240`; crypto_major avg `0.0636` n `8`; equity avg `0.1684` n `169`; fx avg `0.0225` n `6`; index avg `0.002` n `27`; metal avg `0.0938` n `21`; unknown avg `-0.2521` n `1235`
- 1h: commodity avg `-0.1765` n `13`; crypto_alt avg `-0.8485` n `240`; crypto_major avg `-0.4817` n `8`; equity avg `0.4126` n `169`; fx avg `0.0283` n `6`; index avg `0.0317` n `27`; metal avg `0.2127` n `21`; unknown avg `41.7307` n `1239`
- 4h: commodity avg `-0.1923` n `13`; crypto_alt avg `-1.4097` n `240`; crypto_major avg `-0.8571` n `8`; equity avg `-0.7723` n `169`; fx avg `0.0433` n `6`; index avg `-0.0582` n `27`; metal avg `0.8239` n `21`; unknown avg `5.5007` n `1243`
- 24h: commodity avg `-0.908` n `13`; crypto_alt avg `-5.1498` n `240`; crypto_major avg `-4.8437` n `8`; equity avg `-4.0435` n `169`; fx avg `-0.0119` n `6`; index avg `-0.4469` n `27`; metal avg `-0.1124` n `21`; unknown avg `156.8336` n `1093`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1189`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.094`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0908`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0887`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0879`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T21:37:23.856195+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.1891` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.1084` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.0605` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-1.5066` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0156` n `13`; crypto_alt avg `-0.0513` n `240`; crypto_major avg `-0.063` n `8`; equity avg `0.0484` n `169`; fx avg `0.0042` n `6`; index avg `0.0118` n `27`; metal avg `0.0245` n `21`; unknown avg `3.6022` n `1250`
- 1h: commodity avg `-0.0478` n `13`; crypto_alt avg `-0.2046` n `240`; crypto_major avg `-0.5919` n `8`; equity avg `0.0239` n `169`; fx avg `-0.0003` n `6`; index avg `0.0291` n `27`; metal avg `0.0236` n `21`; unknown avg `1.619` n `1172`
- 4h: commodity avg `-0.0687` n `13`; crypto_alt avg `-1.3949` n `240`; crypto_major avg `-2.1292` n `8`; equity avg `-0.6226` n `169`; fx avg `-0.0204` n `6`; index avg `-0.0208` n `27`; metal avg `0.0599` n `21`; unknown avg `-0.4703` n `1145`
- 24h: commodity avg `-0.8837` n `13`; crypto_alt avg `-6.1155` n `240`; crypto_major avg `-7.1621` n `8`; equity avg `-4.025` n `169`; fx avg `0.017` n `6`; index avg `-0.4717` n `27`; metal avg `0.2676` n `21`; unknown avg `23.6293` n `1023`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1193`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1055`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1033`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0946`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0847`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0822`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal

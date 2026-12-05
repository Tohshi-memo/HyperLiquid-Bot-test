# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T02:22:26.196415+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-7.1848` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-7.1381` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `7.1161` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-6.4113` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.07` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0596` n `13`; crypto_alt avg `1.1208` n `240`; crypto_major avg `0.6478` n `8`; equity avg `0.4535` n `169`; fx avg `0.0271` n `6`; index avg `0.0566` n `27`; metal avg `0.0227` n `21`; unknown avg `1.6575` n `1268`
- 1h: commodity avg `0.0059` n `13`; crypto_alt avg `-0.1826` n `240`; crypto_major avg `-0.7488` n `8`; equity avg `0.4566` n `169`; fx avg `0.031` n `6`; index avg `0.0639` n `27`; metal avg `0.0487` n `21`; unknown avg `6.7652` n `1254`
- 4h: commodity avg `-0.0385` n `13`; crypto_alt avg `-7.97` n `240`; crypto_major avg `-7.2233` n `8`; equity avg `-0.812` n `169`; fx avg `0.0143` n `6`; index avg `-0.1072` n `27`; metal avg `-0.0852` n `21`; unknown avg `3.8198` n `1228`
- 24h: commodity avg `-0.9036` n `13`; crypto_alt avg `-13.1891` n `240`; crypto_major avg `-13.6233` n `8`; equity avg `-4.8751` n `169`; fx avg `0.0507` n `6`; index avg `-0.5358` n `27`; metal avg `0.3117` n `21`; unknown avg `1.1511` n `1015`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1326`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1034`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.097`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0891`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.089`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal

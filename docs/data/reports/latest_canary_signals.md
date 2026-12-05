# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T13:37:28.387060+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-4.6591` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `4.6431` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-4.6316` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-3.6737` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.76` - Polymarket crypto volume is unusually high.
- 1h_index_leads_crypto: score `1.5643` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_metal_divergence: score `-1.5602` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0181` n `13`; crypto_alt avg `0.7281` n `240`; crypto_major avg `0.4728` n `8`; equity avg `0.3312` n `169`; fx avg `-0.0002` n `6`; index avg `0.0392` n `27`; metal avg `0.0172` n `21`; unknown avg `4.1117` n `1271`
- 1h: commodity avg `-0.0364` n `13`; crypto_alt avg `-1.2261` n `240`; crypto_major avg `-1.5898` n `8`; equity avg `-0.4049` n `169`; fx avg `-0.0061` n `6`; index avg `-0.0255` n `27`; metal avg `-0.0296` n `21`; unknown avg `4.9137` n `1255`
- 4h: commodity avg `-0.0576` n `13`; crypto_alt avg `-3.9436` n `240`; crypto_major avg `-4.7167` n `8`; equity avg `-1.043` n `169`; fx avg `-0.0156` n `6`; index avg `-0.0736` n `27`; metal avg `-0.0851` n `21`; unknown avg `177.9984` n `1205`
- 24h: commodity avg `-0.2024` n `13`; crypto_alt avg `-14.5348` n `240`; crypto_major avg `-15.8275` n `8`; equity avg `-3.3995` n `169`; fx avg `-0.0434` n `6`; index avg `-0.3137` n `27`; metal avg `0.4172` n `21`; unknown avg `187.2628` n `1071`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1289`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1127`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1054`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1051`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1048`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.1037`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1015`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0979`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal

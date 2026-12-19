# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T00:52:52.683961+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.0027` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `1.8814` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0018` n `13`; crypto_alt avg `0.1465` n `240`; crypto_major avg `0.0048` n `8`; equity avg `0.1223` n `170`; fx avg `0.0016` n `6`; index avg `0.0092` n `27`; metal avg `0.0159` n `21`; unknown avg `0.2181` n `1281`
- 1h: commodity avg `-0.0081` n `13`; crypto_alt avg `0.5743` n `240`; crypto_major avg `1.0965` n `8`; equity avg `0.3033` n `170`; fx avg `0.0021` n `6`; index avg `0.0133` n `27`; metal avg `0.0097` n `21`; unknown avg `0.1551` n `1249`
- 4h: commodity avg `-0.0531` n `13`; crypto_alt avg `1.1177` n `240`; crypto_major avg `1.9496` n `8`; equity avg `0.803` n `170`; fx avg `0.0516` n `6`; index avg `0.0204` n `27`; metal avg `0.0682` n `21`; unknown avg `191.726` n `1061`
- 24h: commodity avg `-0.0955` n `13`; crypto_alt avg `1.8499` n `240`; crypto_major avg `3.5116` n `8`; equity avg `2.8541` n `170`; fx avg `0.0348` n `6`; index avg `0.2046` n `27`; metal avg `-0.1493` n `21`; unknown avg `211.5994` n `961`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1183`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0764`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0726`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal

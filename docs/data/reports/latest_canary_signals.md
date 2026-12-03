# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T17:07:38.800224+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `4.8766` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `4.5284` - Commodity perps and crypto are moving differently; check macro-linked stress.
- polymarket_volume_spike: score `2.05` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0131` n `13`; crypto_alt avg `-0.4383` n `240`; crypto_major avg `-0.5526` n `8`; equity avg `-0.0053` n `169`; fx avg `-0.0134` n `6`; index avg `0.0026` n `27`; metal avg `-0.0138` n `21`; unknown avg `3.6865` n `1247`
- 1h: commodity avg `0.2633` n `13`; crypto_alt avg `-1.6425` n `240`; crypto_major avg `-0.9574` n `8`; equity avg `-0.0297` n `169`; fx avg `-0.0371` n `6`; index avg `-0.0037` n `27`; metal avg `-0.1603` n `21`; unknown avg `6.576` n `1249`
- 4h: commodity avg `0.2459` n `13`; crypto_alt avg `2.5962` n `240`; crypto_major avg `4.7743` n `8`; equity avg `3.4529` n `169`; fx avg `-0.0029` n `6`; index avg `0.2814` n `27`; metal avg `-0.1023` n `21`; unknown avg `178.2167` n `1236`
- 24h: commodity avg `-0.0986` n `13`; crypto_alt avg `-3.4248` n `240`; crypto_major avg `-5.1125` n `8`; equity avg `3.1342` n `169`; fx avg `-0.1749` n `6`; index avg `0.273` n `27`; metal avg `0.5739` n `21`; unknown avg `265.2891` n `1000`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1221`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0941`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.094`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0847`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0806`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0707`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0578`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0577`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `0.0521`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0487`, n `668`, weak_sample_signal

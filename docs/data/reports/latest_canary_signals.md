# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T13:52:31.674024+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.1276` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.0462` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0194` n `13`; crypto_alt avg `-0.0879` n `239`; crypto_major avg `-0.0679` n `8`; equity avg `0.0842` n `168`; fx avg `0.0035` n `6`; index avg `0.0092` n `27`; metal avg `0.0042` n `20`; unknown avg `0.362` n `1267`
- 1h: commodity avg `-0.0316` n `13`; crypto_alt avg `1.2838` n `239`; crypto_major avg `1.3398` n `8`; equity avg `0.5375` n `168`; fx avg `0.0149` n `6`; index avg `0.0633` n `27`; metal avg `0.0347` n `20`; unknown avg `3.3635` n `1259`
- 4h: commodity avg `-0.0336` n `13`; crypto_alt avg `1.7714` n `239`; crypto_major avg `2.094` n `8`; equity avg `1.2452` n `168`; fx avg `0.0055` n `6`; index avg `0.1506` n `27`; metal avg `0.0478` n `20`; unknown avg `227.5582` n `1196`
- 24h: commodity avg `0.0144` n `13`; crypto_alt avg `-0.3715` n `239`; crypto_major avg `1.1201` n `8`; equity avg `1.5788` n `168`; fx avg `0.0241` n `6`; index avg `0.1987` n `27`; metal avg `0.0175` n `20`; unknown avg `47.6822` n `1077`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1542`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1306`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1272`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1182`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0907`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0643`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0628`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0617`, n `668`, weak_sample_signal

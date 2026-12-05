# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T06:37:27.318542+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.2087` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.1418` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `1.6512` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0122` n `13`; crypto_alt avg `-0.3439` n `240`; crypto_major avg `-0.3811` n `8`; equity avg `-0.079` n `169`; fx avg `0.0` n `6`; index avg `-0.0067` n `27`; metal avg `-0.0075` n `21`; unknown avg `0.149` n `1267`
- 1h: commodity avg `-0.0106` n `13`; crypto_alt avg `-0.7601` n `240`; crypto_major avg `-0.5518` n `8`; equity avg `0.0238` n `169`; fx avg `0.0203` n `6`; index avg `0.0038` n `27`; metal avg `-0.0089` n `21`; unknown avg `0.0332` n `1238`
- 4h: commodity avg `0.0397` n `13`; crypto_alt avg `2.469` n `240`; crypto_major avg `2.1815` n `8`; equity avg `0.5303` n `169`; fx avg `-0.0144` n `6`; index avg `0.0314` n `27`; metal avg `-0.0272` n `21`; unknown avg `0.5482` n `1222`
- 24h: commodity avg `-0.7625` n `13`; crypto_alt avg `-11.0749` n `240`; crypto_major avg `-11.5619` n `8`; equity avg `-1.2052` n `169`; fx avg `0.0123` n `6`; index avg `-0.1157` n `27`; metal avg `1.0856` n `21`; unknown avg `-1.1105` n `1011`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.102`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1007`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0783`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0731`, n `668`, weak_sample_signal

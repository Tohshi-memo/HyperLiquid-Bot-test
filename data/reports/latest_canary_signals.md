# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T01:37:30.523138+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.6726` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.5919` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `2.1579` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0074` n `13`; crypto_alt avg `0.7298` n `240`; crypto_major avg `0.9907` n `8`; equity avg `0.1152` n `170`; fx avg `0.0022` n `6`; index avg `0.0064` n `27`; metal avg `0.0232` n `21`; unknown avg `10.47` n `1279`
- 1h: commodity avg `-0.0031` n `13`; crypto_alt avg `0.8564` n `240`; crypto_major avg `0.862` n `8`; equity avg `0.1041` n `170`; fx avg `0.0042` n `6`; index avg `-0.0011` n `27`; metal avg `0.0403` n `21`; unknown avg `10.846` n `1259`
- 4h: commodity avg `-0.0429` n `13`; crypto_alt avg `1.847` n `240`; crypto_major avg `2.6297` n `8`; equity avg `0.4718` n `170`; fx avg `0.0597` n `6`; index avg `0.0045` n `27`; metal avg `0.0378` n `21`; unknown avg `20.9002` n `1225`
- 24h: commodity avg `-0.0607` n `13`; crypto_alt avg `2.514` n `240`; crypto_major avg `4.1052` n `8`; equity avg `3.3569` n `170`; fx avg `-0.0243` n `6`; index avg `0.2701` n `27`; metal avg `-0.1472` n `21`; unknown avg `210.8907` n `961`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1159`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0708`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal

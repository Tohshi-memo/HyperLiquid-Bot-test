# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T02:37:36.378743+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.3107` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.2383` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.8007` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0014` n `13`; crypto_alt avg `0.0738` n `240`; crypto_major avg `-0.0289` n `8`; equity avg `-0.0036` n `170`; fx avg `0.0016` n `6`; index avg `0.003` n `27`; metal avg `0.0038` n `21`; unknown avg `-0.1103` n `1280`
- 1h: commodity avg `-0.0007` n `13`; crypto_alt avg `0.1931` n `240`; crypto_major avg `0.1224` n `8`; equity avg `0.0069` n `170`; fx avg `0.0026` n `6`; index avg `0.0142` n `27`; metal avg `0.0055` n `21`; unknown avg `-0.2701` n `1261`
- 4h: commodity avg `-0.0288` n `13`; crypto_alt avg `1.6892` n `240`; crypto_major avg `2.2819` n `8`; equity avg `0.4812` n `170`; fx avg `0.015` n `6`; index avg `0.0345` n `27`; metal avg `0.0436` n `21`; unknown avg `1.9159` n `1233`
- 24h: commodity avg `-0.0372` n `13`; crypto_alt avg `3.6952` n `240`; crypto_major avg `5.8187` n `8`; equity avg `3.7566` n `170`; fx avg `0.0096` n `6`; index avg `0.318` n `27`; metal avg `0.08` n `21`; unknown avg `212.5861` n `963`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0699`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0676`, n `668`, weak_sample_signal

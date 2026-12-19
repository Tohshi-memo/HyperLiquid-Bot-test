# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T02:41:12.062851+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.2183` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.1467` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.713` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0075` n `13`; crypto_alt avg `-0.0167` n `240`; crypto_major avg `-0.1247` n `8`; equity avg `-0.0145` n `170`; fx avg `0.0022` n `6`; index avg `0.0008` n `27`; metal avg `-0.003` n `21`; unknown avg `-0.1851` n `1282`
- 1h: commodity avg `-0.0067` n `13`; crypto_alt avg `0.1023` n `240`; crypto_major avg `0.0265` n `8`; equity avg `-0.0038` n `170`; fx avg `0.0032` n `6`; index avg `0.012` n `27`; metal avg `-0.0013` n `21`; unknown avg `-0.2994` n `1261`
- 4h: commodity avg `-0.0348` n `13`; crypto_alt avg `1.5964` n `240`; crypto_major avg `2.1835` n `8`; equity avg `0.4705` n `170`; fx avg `0.0157` n `6`; index avg `0.0323` n `27`; metal avg `0.0368` n `21`; unknown avg `0.9012` n `1233`
- 24h: commodity avg `-0.0432` n `13`; crypto_alt avg `3.6006` n `240`; crypto_major avg `5.7163` n `8`; equity avg `3.7451` n `170`; fx avg `0.0102` n `6`; index avg `0.3157` n `27`; metal avg `0.0731` n `21`; unknown avg `213.0013` n `961`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1126`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0699`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0676`, n `668`, weak_sample_signal

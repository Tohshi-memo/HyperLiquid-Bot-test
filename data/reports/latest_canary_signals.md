# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T00:37:37.837519+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.7253` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.01` n `13`; crypto_alt avg `0.4539` n `240`; crypto_major avg `0.9471` n `8`; equity avg `0.1325` n `170`; fx avg `0.0005` n `6`; index avg `0.0071` n `27`; metal avg `-0.0004` n `21`; unknown avg `0.6939` n `1279`
- 1h: commodity avg `-0.0094` n `13`; crypto_alt avg `0.5439` n `240`; crypto_major avg `1.1312` n `8`; equity avg `0.2329` n `170`; fx avg `-0.0001` n `6`; index avg `0.0048` n `27`; metal avg `0.0042` n `21`; unknown avg `1.4066` n `1249`
- 4h: commodity avg `-0.0426` n `13`; crypto_alt avg `0.9366` n `240`; crypto_major avg `1.7604` n `8`; equity avg `0.6627` n `170`; fx avg `0.0363` n `6`; index avg `-0.0054` n `27`; metal avg `0.0351` n `21`; unknown avg `191.7506` n `1061`
- 24h: commodity avg `-0.0413` n `13`; crypto_alt avg `1.8432` n `240`; crypto_major avg `3.5816` n `8`; equity avg `3.0497` n `170`; fx avg `0.0263` n `6`; index avg `0.2423` n `27`; metal avg `-0.1285` n `21`; unknown avg `211.7008` n `961`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1191`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal

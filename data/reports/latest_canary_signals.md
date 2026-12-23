# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T18:37:48.799642+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.5749` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0162` n `13`; crypto_alt avg `0.2766` n `240`; crypto_major avg `0.2804` n `8`; equity avg `0.1165` n `196`; fx avg `0.0018` n `6`; index avg `0.0042` n `27`; metal avg `0.0005` n `21`; unknown avg `0.0249` n `1368`
- 1h: commodity avg `-0.0173` n `13`; crypto_alt avg `0.6429` n `240`; crypto_major avg `0.7681` n `8`; equity avg `0.4669` n `196`; fx avg `0.0137` n `6`; index avg `0.0333` n `27`; metal avg `0.0046` n `21`; unknown avg `0.7101` n `1346`
- 4h: commodity avg `0.1282` n `13`; crypto_alt avg `1.2444` n `240`; crypto_major avg `1.8395` n `8`; equity avg `1.4996` n `196`; fx avg `-0.0185` n `6`; index avg `0.1171` n `27`; metal avg `0.2646` n `21`; unknown avg `3.6035` n `1328`
- 24h: commodity avg `-0.8399` n `13`; crypto_alt avg `3.1521` n `240`; crypto_major avg `3.3935` n `8`; equity avg `1.4724` n `194`; fx avg `-0.0779` n `6`; index avg `0.1475` n `27`; metal avg `0.3389` n `21`; unknown avg `4.645` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1533`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1014`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0971`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0933`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0874`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0661`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal

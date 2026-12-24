# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T21:22:31.939687+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.817` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.7592` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.003` n `13`; crypto_alt avg `-0.0854` n `240`; crypto_major avg `-0.0422` n `8`; equity avg `0.0226` n `198`; fx avg `-0.0038` n `6`; index avg `0.0029` n `27`; metal avg `0.002` n `21`; unknown avg `2.0589` n `1364`
- 1h: commodity avg `0.0095` n `13`; crypto_alt avg `0.2129` n `240`; crypto_major avg `0.2458` n `8`; equity avg `0.0618` n `198`; fx avg `-0.012` n `6`; index avg `0.0067` n `27`; metal avg `0.0108` n `21`; unknown avg `3.3439` n `1204`
- 4h: commodity avg `-0.2128` n `13`; crypto_alt avg `-1.2994` n `240`; crypto_major avg `-1.8197` n `8`; equity avg `-0.5749` n `198`; fx avg `-0.011` n `6`; index avg `-0.0605` n `27`; metal avg `-0.0027` n `21`; unknown avg `3.8643` n `1194`
- 24h: commodity avg `-0.5669` n `13`; crypto_alt avg `1.4994` n `240`; crypto_major avg `1.7857` n `8`; equity avg `0.2577` n `197`; fx avg `0.0557` n `6`; index avg `-0.0387` n `27`; metal avg `0.2755` n `21`; unknown avg `26.8456` n `1105`

## Correlations

- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1363`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1316`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1103`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.08`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.072`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0708`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0619`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0602`, n `668`, weak_sample_signal

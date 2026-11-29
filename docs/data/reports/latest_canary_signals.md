# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T10:07:29.809971+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.6167` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.555` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0053` n `13`; crypto_alt avg `-0.0912` n `238`; crypto_major avg `-0.0398` n `8`; equity avg `-0.0032` n `151`; fx avg `-0.0005` n `6`; index avg `0.0026` n `27`; metal avg `-0.0192` n `20`; unknown avg `-0.3325` n `1190`
- 1h: commodity avg `-0.0045` n `13`; crypto_alt avg `-0.3039` n `238`; crypto_major avg `-0.3113` n `8`; equity avg `-0.1659` n `151`; fx avg `0.0091` n `6`; index avg `-0.0226` n `27`; metal avg `-0.0302` n `20`; unknown avg `177.3397` n `1162`
- 4h: commodity avg `-0.0763` n `13`; crypto_alt avg `-1.3946` n `238`; crypto_major avg `-1.6833` n `8`; equity avg `-0.6917` n `151`; fx avg `0.0155` n `6`; index avg `-0.0666` n `27`; metal avg `-0.1283` n `20`; unknown avg `1.9029` n `1144`
- 24h: commodity avg `0.0533` n `13`; crypto_alt avg `-2.9092` n `238`; crypto_major avg `-1.7118` n `8`; equity avg `-0.0288` n `151`; fx avg `0.0163` n `6`; index avg `0.0195` n `27`; metal avg `-0.0926` n `20`; unknown avg `47.7111` n `1067`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.149`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1181`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1008`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0934`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0586`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0562`, n `668`, weak_sample_signal

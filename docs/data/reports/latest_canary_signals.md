# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T16:22:27.016103+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.551` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.4722` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0045` n `13`; crypto_alt avg `0.1469` n `240`; crypto_major avg `0.153` n `8`; equity avg `0.0558` n `198`; fx avg `0.0026` n `6`; index avg `0.0037` n `27`; metal avg `0.0112` n `21`; unknown avg `0.314` n `1372`
- 1h: commodity avg `-0.0052` n `13`; crypto_alt avg `0.09` n `240`; crypto_major avg `0.1378` n `8`; equity avg `0.0793` n `198`; fx avg `0.0137` n `6`; index avg `0.0031` n `27`; metal avg `0.0354` n `21`; unknown avg `4.9191` n `1346`
- 4h: commodity avg `0.0645` n `13`; crypto_alt avg `-1.4408` n `240`; crypto_major avg `-1.5165` n `8`; equity avg `-0.2715` n `198`; fx avg `-0.0008` n `6`; index avg `-0.0443` n `27`; metal avg `0.0345` n `21`; unknown avg `6.8619` n `1339`
- 24h: commodity avg `0.0472` n `13`; crypto_alt avg `-1.0813` n `240`; crypto_major avg `-0.8999` n `8`; equity avg `-0.7837` n `198`; fx avg `-0.0481` n `6`; index avg `-0.1259` n `27`; metal avg `0.08` n `21`; unknown avg `5.1618` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1045`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0718`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0652`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0624`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0571`, n `668`, weak_sample_signal

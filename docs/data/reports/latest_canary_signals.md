# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T08:15:09.245897+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3193` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0327` n `13`; crypto_alt avg `0.1689` n `240`; crypto_major avg `0.1915` n `8`; equity avg `0.0518` n `206`; fx avg `0.0093` n `6`; index avg `-0.0064` n `27`; metal avg `0.0335` n `21`; unknown avg `1.3343` n `1410`
- 1h: commodity avg `-0.0884` n `13`; crypto_alt avg `-0.3618` n `240`; crypto_major avg `-0.739` n `8`; equity avg `-0.0998` n `206`; fx avg `0.0058` n `6`; index avg `-0.0133` n `27`; metal avg `0.0107` n `21`; unknown avg `1.725` n `1340`
- 4h: commodity avg `-0.0395` n `13`; crypto_alt avg `-0.7198` n `240`; crypto_major avg `-1.2925` n `8`; equity avg `0.0799` n `206`; fx avg `-0.0362` n `6`; index avg `0.0268` n `27`; metal avg `0.1195` n `21`; unknown avg `2.4444` n `1308`
- 24h: commodity avg `-0.3075` n `13`; crypto_alt avg `1.5747` n `240`; crypto_major avg `0.6007` n `8`; equity avg `1.9615` n `206`; fx avg `-0.1223` n `6`; index avg `0.1807` n `27`; metal avg `0.4219` n `21`; unknown avg `6.0862` n `1030`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1362`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.136`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1339`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.132`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1194`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0972`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0929`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal

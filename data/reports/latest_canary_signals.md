# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T02:22:51.984779+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.6` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.4313` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0162` n `13`; crypto_alt avg `0.0146` n `240`; crypto_major avg `-0.068` n `8`; equity avg `0.1099` n `206`; fx avg `-0.0257` n `6`; index avg `0.0008` n `27`; metal avg `-0.0576` n `21`; unknown avg `0.6503` n `1373`
- 1h: commodity avg `0.0799` n `13`; crypto_alt avg `-0.2737` n `240`; crypto_major avg `-0.4394` n `8`; equity avg `-0.1956` n `206`; fx avg `-0.0488` n `6`; index avg `-0.0351` n `27`; metal avg `-0.1768` n `21`; unknown avg `0.2465` n `1347`
- 4h: commodity avg `-0.4715` n `13`; crypto_alt avg `-1.4526` n `240`; crypto_major avg `-1.5796` n `8`; equity avg `-1.018` n `206`; fx avg `0.0001` n `6`; index avg `-0.1483` n `27`; metal avg `-0.3716` n `21`; unknown avg `2.1402` n `1307`
- 24h: commodity avg `-0.4937` n `13`; crypto_alt avg `-1.3241` n `240`; crypto_major avg `-0.8015` n `8`; equity avg `-0.7122` n `206`; fx avg `0.0156` n `6`; index avg `-0.0949` n `27`; metal avg `-0.2989` n `21`; unknown avg `172.8821` n `1001`

## Correlations

- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1247`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.12`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1104`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1089`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1031`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal

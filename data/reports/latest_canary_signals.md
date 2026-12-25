# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T13:37:27.497106+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.2302` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0029` n `13`; crypto_alt avg `0.0276` n `240`; crypto_major avg `0.1084` n `8`; equity avg `-0.0106` n `198`; fx avg `0.0003` n `6`; index avg `0.0002` n `27`; metal avg `-0.0127` n `21`; unknown avg `-0.444` n `1368`
- 1h: commodity avg `0.0541` n `13`; crypto_alt avg `-0.9197` n `240`; crypto_major avg `-1.2501` n `8`; equity avg `-0.1847` n `198`; fx avg `-0.0034` n `6`; index avg `-0.0199` n `27`; metal avg `-0.0312` n `21`; unknown avg `5.625` n `1354`
- 4h: commodity avg `0.2206` n `13`; crypto_alt avg `-0.796` n `240`; crypto_major avg `-0.7307` n `8`; equity avg `0.0061` n `198`; fx avg `-0.036` n `6`; index avg `0.0098` n `27`; metal avg `0.0116` n `21`; unknown avg `9.3329` n `1336`
- 24h: commodity avg `-0.0447` n `13`; crypto_alt avg `0.5152` n `240`; crypto_major avg `0.8859` n `8`; equity avg `0.0891` n `198`; fx avg `-0.0155` n `6`; index avg `-0.0445` n `27`; metal avg `0.0181` n `21`; unknown avg `0.0986` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1201`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0835`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0734`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0669`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0639`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0586`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal

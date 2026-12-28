# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T01:52:28.728721+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.25` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.1638` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0506` n `13`; crypto_alt avg `-0.3856` n `240`; crypto_major avg `-0.4942` n `8`; equity avg `-0.0666` n `206`; fx avg `-0.02` n `6`; index avg `-0.0056` n `27`; metal avg `-0.151` n `21`; unknown avg `0.6955` n `1375`
- 1h: commodity avg `0.079` n `13`; crypto_alt avg `-0.4653` n `240`; crypto_major avg `-0.555` n `8`; equity avg `-0.7876` n `206`; fx avg `0.0112` n `6`; index avg `-0.0789` n `27`; metal avg `-0.1428` n `21`; unknown avg `-0.0107` n `1343`
- 4h: commodity avg `-0.4204` n `13`; crypto_alt avg `-1.4841` n `240`; crypto_major avg `-1.334` n `8`; equity avg `-1.2791` n `206`; fx avg `0.0348` n `6`; index avg `-0.1702` n `27`; metal avg `-0.3313` n `21`; unknown avg `1.332` n `1285`
- 24h: commodity avg `-0.4509` n `13`; crypto_alt avg `-1.8562` n `240`; crypto_major avg `-1.1977` n `8`; equity avg `-1.0781` n `206`; fx avg `0.0577` n `6`; index avg `-0.1211` n `27`; metal avg `-0.262` n `21`; unknown avg `172.0094` n `1001`

## Correlations

- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1347`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1278`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1266`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1211`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0914`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0765`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal

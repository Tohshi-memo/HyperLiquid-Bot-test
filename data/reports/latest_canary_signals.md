# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T10:07:29.931874+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2095` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0165` n `13`; crypto_alt avg `-0.0485` n `240`; crypto_major avg `-0.1672` n `8`; equity avg `-0.0965` n `169`; fx avg `0.0191` n `6`; index avg `-0.0098` n `27`; metal avg `0.0197` n `21`; unknown avg `0.1411` n `1264`
- 1h: commodity avg `0.0339` n `13`; crypto_alt avg `-0.3012` n `240`; crypto_major avg `-0.5001` n `8`; equity avg `-0.0355` n `169`; fx avg `0.0429` n `6`; index avg `0.0044` n `27`; metal avg `-0.002` n `21`; unknown avg `-0.0512` n `1262`
- 4h: commodity avg `-0.0127` n `13`; crypto_alt avg `-0.8722` n `240`; crypto_major avg `-1.1897` n `8`; equity avg `-0.0316` n `169`; fx avg `0.0437` n `6`; index avg `0.0198` n `27`; metal avg `-0.1854` n `21`; unknown avg `0.2746` n `1204`
- 24h: commodity avg `0.0768` n `13`; crypto_alt avg `-0.0258` n `240`; crypto_major avg `-0.2544` n `8`; equity avg `0.5078` n `169`; fx avg `0.146` n `6`; index avg `-0.049` n `27`; metal avg `-0.4088` n `21`; unknown avg `44.0931` n `1146`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1874`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.162`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1588`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1371`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1368`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.122`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1091`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1082`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0833`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T08:37:26.863631+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3064` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0329` n `13`; crypto_alt avg `0.4781` n `240`; crypto_major avg `0.6349` n `8`; equity avg `0.2956` n `169`; fx avg `-0.0012` n `6`; index avg `0.0242` n `27`; metal avg `0.0832` n `21`; unknown avg `0.3185` n `1215`
- 1h: commodity avg `-0.1188` n `13`; crypto_alt avg `-0.4904` n `240`; crypto_major avg `-0.8087` n `8`; equity avg `0.2377` n `169`; fx avg `0.0176` n `6`; index avg `0.0238` n `27`; metal avg `0.1511` n `21`; unknown avg `161.0963` n `1179`
- 4h: commodity avg `-0.2245` n `13`; crypto_alt avg `-1.1859` n `240`; crypto_major avg `-1.4399` n `8`; equity avg `-1.1937` n `169`; fx avg `0.0861` n `6`; index avg `-0.1335` n `27`; metal avg `-0.2724` n `21`; unknown avg `22.5866` n `1155`
- 24h: commodity avg `-0.5465` n `13`; crypto_alt avg `-1.8484` n `240`; crypto_major avg `-2.8424` n `8`; equity avg `-2.04` n `169`; fx avg `0.0003` n `6`; index avg `-0.2917` n `27`; metal avg `-0.5153` n `21`; unknown avg `436.1996` n `972`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1038`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0719`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0707`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0643`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0635`, n `668`, weak_sample_signal

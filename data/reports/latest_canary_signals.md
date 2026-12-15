# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T01:07:29.392561+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.4243` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0985` n `13`; crypto_alt avg `-0.0944` n `240`; crypto_major avg `-0.1482` n `8`; equity avg `-0.245` n `169`; fx avg `-0.0136` n `6`; index avg `-0.0129` n `27`; metal avg `-0.0614` n `21`; unknown avg `0.3289` n `1265`
- 1h: commodity avg `-0.0938` n `13`; crypto_alt avg `-0.6279` n `240`; crypto_major avg `-0.3561` n `8`; equity avg `-0.2577` n `169`; fx avg `0.0525` n `6`; index avg `-0.0499` n `27`; metal avg `0.0761` n `21`; unknown avg `0.3192` n `1267`
- 4h: commodity avg `-0.2102` n `13`; crypto_alt avg `-1.573` n `240`; crypto_major avg `-1.4287` n `8`; equity avg `-0.045` n `169`; fx avg `0.0366` n `6`; index avg `-0.0044` n `27`; metal avg `0.045` n `21`; unknown avg `-0.2562` n `1219`
- 24h: commodity avg `-0.4636` n `13`; crypto_alt avg `-3.9401` n `240`; crypto_major avg `-3.7187` n `8`; equity avg `-2.5657` n `169`; fx avg `-0.0195` n `6`; index avg `-0.2871` n `27`; metal avg `-0.9299` n `21`; unknown avg `203.4902` n `985`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1696`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1427`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1235`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1206`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1162`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1118`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1104`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0999`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0974`, n `668`, weak_sample_signal

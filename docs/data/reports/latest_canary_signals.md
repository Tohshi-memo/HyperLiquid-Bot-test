# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T16:52:34.601251+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1744` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0263` n `13`; crypto_alt avg `0.2641` n `240`; crypto_major avg `0.3511` n `8`; equity avg `0.2724` n `169`; fx avg `0.0018` n `6`; index avg `0.0223` n `27`; metal avg `0.0212` n `21`; unknown avg `-0.2438` n `1280`
- 1h: commodity avg `-0.1635` n `13`; crypto_alt avg `-0.1562` n `240`; crypto_major avg `-0.102` n `8`; equity avg `0.2876` n `169`; fx avg `0.0199` n `6`; index avg `0.0237` n `27`; metal avg `-0.0641` n `21`; unknown avg `-0.2658` n `1250`
- 4h: commodity avg `-0.2117` n `13`; crypto_alt avg `-1.1858` n `240`; crypto_major avg `-1.2534` n `8`; equity avg `-0.0948` n `169`; fx avg `0.0352` n `6`; index avg `-0.079` n `27`; metal avg `-0.0315` n `21`; unknown avg `29.5209` n `1250`
- 24h: commodity avg `-0.4285` n `13`; crypto_alt avg `-2.3137` n `240`; crypto_major avg `-2.2782` n `8`; equity avg `-0.5515` n `169`; fx avg `0.2207` n `6`; index avg `-0.1599` n `27`; metal avg `0.3095` n `21`; unknown avg `38.3828` n `1115`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1585`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.146`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1391`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1192`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1192`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1188`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.114`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0993`, n `668`, weak_sample_signal

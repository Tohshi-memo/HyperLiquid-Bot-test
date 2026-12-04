# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T07:52:29.285534+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.6703` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.023` n `13`; crypto_alt avg `-0.5775` n `240`; crypto_major avg `-0.6989` n `8`; equity avg `-0.1467` n `169`; fx avg `-0.0034` n `6`; index avg `-0.0152` n `27`; metal avg `-0.0501` n `21`; unknown avg `22.3541` n `1267`
- 1h: commodity avg `-0.1334` n `13`; crypto_alt avg `-1.0402` n `240`; crypto_major avg `-0.7463` n `8`; equity avg `-0.4459` n `169`; fx avg `0.0213` n `6`; index avg `-0.0387` n `27`; metal avg `-0.0953` n `21`; unknown avg `-0.2909` n `1255`
- 4h: commodity avg `-0.1472` n `13`; crypto_alt avg `-1.4484` n `240`; crypto_major avg `-1.8247` n `8`; equity avg `-1.3885` n `169`; fx avg `0.0475` n `6`; index avg `-0.1544` n `27`; metal avg `-0.5248` n `21`; unknown avg `0.0069` n `1217`
- 24h: commodity avg `-0.5094` n `13`; crypto_alt avg `-1.7407` n `240`; crypto_major avg `-2.6299` n `8`; equity avg `-2.3539` n `169`; fx avg `-0.0518` n `6`; index avg `-0.3406` n `27`; metal avg `-0.8428` n `21`; unknown avg `420.7917` n `1008`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1081`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0674`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0627`, n `668`, weak_sample_signal

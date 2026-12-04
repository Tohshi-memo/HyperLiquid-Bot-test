# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T07:37:25.925686+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3766` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0136` n `13`; crypto_alt avg `-0.0096` n `240`; crypto_major avg `0.0992` n `8`; equity avg `-0.0429` n `169`; fx avg `0.0102` n `6`; index avg `-0.0007` n `27`; metal avg `0.0219` n `21`; unknown avg `3.589` n `1265`
- 1h: commodity avg `-0.0869` n `13`; crypto_alt avg `-0.565` n `240`; crypto_major avg `-0.7293` n `8`; equity avg `-0.3864` n `169`; fx avg `0.0126` n `6`; index avg `-0.0249` n `27`; metal avg `-0.0876` n `21`; unknown avg `-0.44` n `1255`
- 4h: commodity avg `-0.1159` n `13`; crypto_alt avg `-1.0505` n `240`; crypto_major avg `-1.5506` n `8`; equity avg `-1.4737` n `169`; fx avg `0.067` n `6`; index avg `-0.174` n `27`; metal avg `-0.4881` n `21`; unknown avg `8.4341` n `1219`
- 24h: commodity avg `-0.5043` n `13`; crypto_alt avg `-1.2158` n `240`; crypto_major avg `-2.1279` n `8`; equity avg `-2.2793` n `169`; fx avg `-0.0526` n `6`; index avg `-0.3332` n `27`; metal avg `-0.8268` n `21`; unknown avg `468.3551` n `1010`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1074`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.088`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0666`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0636`, n `668`, weak_sample_signal

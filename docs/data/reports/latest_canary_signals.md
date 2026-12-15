# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T16:37:31.987173+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2921` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0247` n `13`; crypto_alt avg `-0.4083` n `240`; crypto_major avg `-0.4976` n `8`; equity avg `-0.4332` n `169`; fx avg `0.0132` n `6`; index avg `-0.0545` n `27`; metal avg `-0.065` n `21`; unknown avg `0.6423` n `1280`
- 1h: commodity avg `-0.1824` n `13`; crypto_alt avg `0.067` n `240`; crypto_major avg `-0.0177` n `8`; equity avg `0.5267` n `169`; fx avg `0.0272` n `6`; index avg `0.0316` n `27`; metal avg `0.0514` n `21`; unknown avg `66.5584` n `1254`
- 4h: commodity avg `-0.1975` n `13`; crypto_alt avg `-1.4543` n `240`; crypto_major avg `-1.3798` n `8`; equity avg `-0.2682` n `169`; fx avg `0.0267` n `6`; index avg `-0.0877` n `27`; metal avg `-0.0349` n `21`; unknown avg `66.8127` n `1252`
- 24h: commodity avg `-0.4008` n `13`; crypto_alt avg `-3.1536` n `240`; crypto_major avg `-3.2627` n `8`; equity avg `-1.5092` n `169`; fx avg `0.217` n `6`; index avg `-0.274` n `27`; metal avg `0.2341` n `21`; unknown avg `75.6942` n `1115`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1583`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1479`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.142`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1233`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1205`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1189`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1115`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0977`, n `668`, weak_sample_signal

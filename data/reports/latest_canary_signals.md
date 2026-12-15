# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T00:07:25.489788+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.069` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.0449` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0591` n `13`; crypto_alt avg `0.1077` n `240`; crypto_major avg `0.0544` n `8`; equity avg `-0.1065` n `169`; fx avg `-0.001` n `6`; index avg `-0.0406` n `27`; metal avg `0.0016` n `21`; unknown avg `0.0265` n `1251`
- 1h: commodity avg `-0.1252` n `13`; crypto_alt avg `0.3656` n `240`; crypto_major avg `0.6467` n `8`; equity avg `0.1831` n `169`; fx avg `-0.0025` n `6`; index avg `-0.0079` n `27`; metal avg `-0.0013` n `21`; unknown avg `0.3605` n `1251`
- 4h: commodity avg `-0.1696` n `13`; crypto_alt avg `-1.8619` n `240`; crypto_major avg `-2.1174` n `8`; equity avg `-0.7067` n `169`; fx avg `-0.0136` n `6`; index avg `-0.0484` n `27`; metal avg `-0.0725` n `21`; unknown avg `0.6272` n `1205`
- 24h: commodity avg `-0.3034` n `13`; crypto_alt avg `-3.0649` n `240`; crypto_major avg `-3.2407` n `8`; equity avg `-1.8682` n `169`; fx avg `-0.1554` n `6`; index avg `-0.1651` n `27`; metal avg `-1.0069` n `21`; unknown avg `203.2651` n `985`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1736`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1425`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1244`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1185`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1124`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1064`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal

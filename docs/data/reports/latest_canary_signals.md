# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T01:22:26.611487+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.13` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.081` n `13`; crypto_alt avg `0.3368` n `240`; crypto_major avg `0.5265` n `8`; equity avg `0.0729` n `169`; fx avg `0.0043` n `6`; index avg `0.0055` n `27`; metal avg `-0.0584` n `21`; unknown avg `0.2332` n `1278`
- 1h: commodity avg `0.0993` n `13`; crypto_alt avg `0.4917` n `240`; crypto_major avg `0.329` n `8`; equity avg `-0.041` n `169`; fx avg `0.0292` n `6`; index avg `0.0296` n `27`; metal avg `-0.0496` n `21`; unknown avg `3.61` n `1266`
- 4h: commodity avg `0.1108` n `13`; crypto_alt avg `-0.3604` n `240`; crypto_major avg `-1.2468` n `8`; equity avg `-0.976` n `169`; fx avg `0.1224` n `6`; index avg `-0.1168` n `27`; metal avg `-0.2095` n `21`; unknown avg `1.1032` n `1230`
- 24h: commodity avg `-0.0569` n `13`; crypto_alt avg `0.3236` n `240`; crypto_major avg `-0.6343` n `8`; equity avg `-1.2827` n `169`; fx avg `0.2854` n `6`; index avg `-0.2681` n `27`; metal avg `0.1567` n `21`; unknown avg `44.0858` n `1133`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1682`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1568`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1494`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1402`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1312`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1258`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1237`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1135`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1126`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T02:52:30.134695+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.7` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.1558` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0628` n `13`; crypto_alt avg `-0.3351` n `240`; crypto_major avg `-0.2251` n `8`; equity avg `-0.1564` n `206`; fx avg `-0.0256` n `6`; index avg `-0.0094` n `27`; metal avg `-0.0687` n `21`; unknown avg `3.8119` n `1370`
- 1h: commodity avg `0.1526` n `13`; crypto_alt avg `-0.1092` n `240`; crypto_major avg `-0.1712` n `8`; equity avg `0.3616` n `206`; fx avg `-0.066` n `6`; index avg `0.0446` n `27`; metal avg `-0.0869` n `21`; unknown avg `4.5063` n `1339`
- 4h: commodity avg `-0.2539` n `13`; crypto_alt avg `-1.2056` n `240`; crypto_major avg `-1.2793` n `8`; equity avg `-0.9363` n `206`; fx avg `-0.0251` n `6`; index avg `-0.1235` n `27`; metal avg `-0.3992` n `21`; unknown avg `1.4761` n `1311`
- 24h: commodity avg `-0.2902` n `13`; crypto_alt avg `-1.8249` n `240`; crypto_major avg `-1.1099` n `8`; equity avg `-0.6932` n `206`; fx avg `0.0038` n `6`; index avg `-0.0735` n `27`; metal avg `-0.3504` n `21`; unknown avg `173.9113` n `995`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.135`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1237`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1007`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal

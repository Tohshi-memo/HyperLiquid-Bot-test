# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T22:22:33.129529+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.05` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.009` n `13`; crypto_alt avg `-0.1045` n `240`; crypto_major avg `-0.6023` n `8`; equity avg `-0.0285` n `169`; fx avg `-0.0445` n `6`; index avg `-0.0015` n `27`; metal avg `0.0071` n `21`; unknown avg `157.9428` n `1267`
- 1h: commodity avg `0.0159` n `13`; crypto_alt avg `0.5383` n `240`; crypto_major avg `0.0005` n `8`; equity avg `0.132` n `169`; fx avg `-0.0676` n `6`; index avg `0.0073` n `27`; metal avg `-0.0079` n `21`; unknown avg `457.5134` n `1251`
- 4h: commodity avg `0.0161` n `13`; crypto_alt avg `0.8907` n `240`; crypto_major avg `-0.283` n `8`; equity avg `-0.2395` n `169`; fx avg `0.0184` n `6`; index avg `-0.0473` n `27`; metal avg `0.0247` n `21`; unknown avg `45.742` n `1199`
- 24h: commodity avg `-0.0172` n `13`; crypto_alt avg `-6.3521` n `240`; crypto_major avg `-7.3111` n `8`; equity avg `-0.4745` n `169`; fx avg `0.0126` n `6`; index avg `-0.0856` n `27`; metal avg `-0.1293` n `21`; unknown avg `246.1498` n `1064`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1186`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1014`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0999`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0921`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.067`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.065`, n `668`, weak_sample_signal

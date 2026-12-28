# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T06:22:33.198304+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.72` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0203` n `13`; crypto_alt avg `-0.1421` n `240`; crypto_major avg `-0.0439` n `8`; equity avg `-0.0552` n `206`; fx avg `0.0139` n `6`; index avg `-0.0029` n `27`; metal avg `0.0079` n `21`; unknown avg `-0.2065` n `1380`
- 1h: commodity avg `-0.0279` n `13`; crypto_alt avg `-0.1989` n `240`; crypto_major avg `-0.0305` n `8`; equity avg `-0.2972` n `206`; fx avg `0.0197` n `6`; index avg `0.0031` n `27`; metal avg `0.0291` n `21`; unknown avg `0.3556` n `1328`
- 4h: commodity avg `0.0812` n `13`; crypto_alt avg `-0.7106` n `240`; crypto_major avg `-0.4707` n `8`; equity avg `-0.8102` n `206`; fx avg `0.0342` n `6`; index avg `-0.0181` n `27`; metal avg `0.1126` n `21`; unknown avg `4.0798` n `1288`
- 24h: commodity avg `-0.3941` n `13`; crypto_alt avg `-2.421` n `240`; crypto_major avg `-1.4268` n `8`; equity avg `-1.5922` n `206`; fx avg `0.0451` n `6`; index avg `-0.1163` n `27`; metal avg `-0.2135` n `21`; unknown avg `159.3343` n `1091`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1298`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1237`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1106`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1018`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0953`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0901`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal

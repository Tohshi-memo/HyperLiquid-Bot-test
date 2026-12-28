# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T05:37:37.101342+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.72` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0064` n `13`; crypto_alt avg `-0.1885` n `240`; crypto_major avg `-0.1828` n `8`; equity avg `-0.1869` n `206`; fx avg `0.0034` n `6`; index avg `-0.0099` n `27`; metal avg `-0.0871` n `21`; unknown avg `-0.1106` n `1374`
- 1h: commodity avg `0.002` n `13`; crypto_alt avg `-0.0201` n `240`; crypto_major avg `-0.0841` n `8`; equity avg `-0.4747` n `206`; fx avg `0.0087` n `6`; index avg `-0.0313` n `27`; metal avg `-0.0513` n `21`; unknown avg `9.3459` n `1352`
- 4h: commodity avg `0.1205` n `13`; crypto_alt avg `-0.7956` n `240`; crypto_major avg `-0.9794` n `8`; equity avg `-0.4412` n `206`; fx avg `-0.0493` n `6`; index avg `-0.0146` n `27`; metal avg `-0.1926` n `21`; unknown avg `3.7882` n `1309`
- 24h: commodity avg `-0.3646` n `13`; crypto_alt avg `-2.2482` n `240`; crypto_major avg `-1.6559` n `8`; equity avg `-1.4838` n `206`; fx avg `0.0347` n `6`; index avg `-0.1252` n `27`; metal avg `-0.3266` n `21`; unknown avg `412.3197` n `1099`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1435`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1409`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1098`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1061`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0994`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.075`, n `668`, weak_sample_signal

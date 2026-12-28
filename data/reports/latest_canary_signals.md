# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T06:52:31.323903+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.71` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0016` n `13`; crypto_alt avg `0.0959` n `240`; crypto_major avg `-0.0707` n `8`; equity avg `-0.0114` n `206`; fx avg `-0.0106` n `6`; index avg `-0.0042` n `27`; metal avg `0.0297` n `21`; unknown avg `1.7596` n `1380`
- 1h: commodity avg `-0.0198` n `13`; crypto_alt avg `-0.0473` n `240`; crypto_major avg `-0.1834` n `8`; equity avg `-0.0969` n `206`; fx avg `0.0095` n `6`; index avg `0.0032` n `27`; metal avg `0.0789` n `21`; unknown avg `43.0028` n `1336`
- 4h: commodity avg `-0.1082` n `13`; crypto_alt avg `-0.3008` n `240`; crypto_major avg `-0.3905` n `8`; equity avg `-0.8577` n `206`; fx avg `0.0578` n `6`; index avg `-0.0416` n `27`; metal avg `0.1673` n `21`; unknown avg `1.8539` n `1292`
- 24h: commodity avg `-0.3917` n `13`; crypto_alt avg `-2.5737` n `240`; crypto_major avg `-1.8448` n `8`; equity avg `-1.6911` n `206`; fx avg `0.0507` n `6`; index avg `-0.1203` n `27`; metal avg `-0.2088` n `21`; unknown avg `160.7084` n `1095`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1239`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1189`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1127`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1127`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1115`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.099`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0953`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0898`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal

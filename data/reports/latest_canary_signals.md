# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T19:37:38.656408+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.79` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0434` n `13`; crypto_alt avg `-0.0815` n `240`; crypto_major avg `0.0052` n `8`; equity avg `0.0942` n `206`; fx avg `0.0002` n `6`; index avg `0.0065` n `27`; metal avg `-0.0167` n `21`; unknown avg `0.3119` n `1376`
- 1h: commodity avg `0.0502` n `13`; crypto_alt avg `-0.0321` n `240`; crypto_major avg `0.0454` n `8`; equity avg `0.2092` n `206`; fx avg `0.0119` n `6`; index avg `0.0286` n `27`; metal avg `0.0463` n `21`; unknown avg `3.1636` n `1352`
- 4h: commodity avg `0.0704` n `13`; crypto_alt avg `-0.424` n `240`; crypto_major avg `-0.0847` n `8`; equity avg `0.3408` n `206`; fx avg `-0.0024` n `6`; index avg `0.0453` n `27`; metal avg `-0.0268` n `21`; unknown avg `124.2625` n `1300`
- 24h: commodity avg `-0.8486` n `13`; crypto_alt avg `-3.7881` n `240`; crypto_major avg `-3.2272` n `8`; equity avg `-1.2055` n `206`; fx avg `0.063` n `6`; index avg `-0.0407` n `27`; metal avg `-0.5309` n `21`; unknown avg `489.9988` n `993`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1284`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.126`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1201`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1132`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1128`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1097`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1047`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0953`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0908`, n `668`, weak_sample_signal

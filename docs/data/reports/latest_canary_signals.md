# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T07:07:29.199506+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.65` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0336` n `13`; crypto_alt avg `-0.3272` n `240`; crypto_major avg `-0.0824` n `8`; equity avg `-0.0822` n `206`; fx avg `0.0101` n `6`; index avg `-0.0011` n `27`; metal avg `-0.0724` n `21`; unknown avg `-0.2125` n `1356`
- 1h: commodity avg `0.0221` n `13`; crypto_alt avg `-0.4553` n `240`; crypto_major avg `-0.3526` n `8`; equity avg `-0.1434` n `206`; fx avg `0.0287` n `6`; index avg `-0.0052` n `27`; metal avg `-0.0595` n `21`; unknown avg `-0.3419` n `1356`
- 4h: commodity avg `0.0067` n `13`; crypto_alt avg `-0.5753` n `240`; crypto_major avg `-0.4318` n `8`; equity avg `-0.9484` n `206`; fx avg `0.0479` n `6`; index avg `-0.0475` n `27`; metal avg `0.0993` n `21`; unknown avg `3.8476` n `1300`
- 24h: commodity avg `-0.3575` n `13`; crypto_alt avg `-3.0188` n `240`; crypto_major avg `-2.1181` n `8`; equity avg `-1.799` n `206`; fx avg `0.0607` n `6`; index avg `-0.1213` n `27`; metal avg `-0.2781` n `21`; unknown avg `159.5861` n `1089`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1176`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1142`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1117`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0995`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0977`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0877`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal

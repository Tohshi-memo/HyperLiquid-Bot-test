# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T16:37:26.711699+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0427` n `13`; crypto_alt avg `-0.5074` n `240`; crypto_major avg `-0.5492` n `8`; equity avg `-0.4425` n `169`; fx avg `-0.0114` n `6`; index avg `-0.0538` n `27`; metal avg `-0.084` n `21`; unknown avg `2.0457` n `1279`
- 1h: commodity avg `-0.1827` n `13`; crypto_alt avg `-0.4825` n `240`; crypto_major avg `-0.5605` n `8`; equity avg `-0.7808` n `169`; fx avg `-0.0083` n `6`; index avg `-0.0645` n `27`; metal avg `-0.1759` n `21`; unknown avg `3.9422` n `1253`
- 4h: commodity avg `-0.1699` n `13`; crypto_alt avg `-0.4148` n `240`; crypto_major avg `-0.0785` n `8`; equity avg `0.4331` n `169`; fx avg `-0.0643` n `6`; index avg `0.0614` n `27`; metal avg `-0.3889` n `21`; unknown avg `-0.1735` n `1251`
- 24h: commodity avg `-0.1212` n `13`; crypto_alt avg `-0.6743` n `240`; crypto_major avg `-0.6681` n `8`; equity avg `-0.3917` n `169`; fx avg `-0.077` n `6`; index avg `-0.0412` n `27`; metal avg `-0.7714` n `21`; unknown avg `1.1951` n `1017`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1701`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1187`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1145`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1142`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1136`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1053`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.095`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal

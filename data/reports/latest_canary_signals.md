# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T14:07:36.032788+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.97` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.1587` n `13`; crypto_alt avg `0.0982` n `240`; crypto_major avg `-0.0472` n `8`; equity avg `0.1522` n `206`; fx avg `-0.0086` n `6`; index avg `0.0243` n `27`; metal avg `0.1141` n `21`; unknown avg `0.1549` n `1352`
- 1h: commodity avg `-0.0202` n `13`; crypto_alt avg `0.1595` n `240`; crypto_major avg `0.2432` n `8`; equity avg `0.2951` n `206`; fx avg `-0.0049` n `6`; index avg `0.021` n `27`; metal avg `0.0961` n `21`; unknown avg `1.5265` n `1352`
- 4h: commodity avg `-0.1584` n `13`; crypto_alt avg `0.4175` n `240`; crypto_major avg `0.4241` n `8`; equity avg `0.2761` n `206`; fx avg `-0.04` n `6`; index avg `0.0144` n `27`; metal avg `0.0052` n `21`; unknown avg `249.5777` n `1268`
- 24h: commodity avg `-0.4769` n `13`; crypto_alt avg `-2.9746` n `240`; crypto_major avg `-2.1251` n `8`; equity avg `-1.8844` n `206`; fx avg `0.0914` n `6`; index avg `-0.118` n `27`; metal avg `-0.3599` n `21`; unknown avg `316.453` n `995`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1153`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1084`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1027`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0847`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0766`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0667`, n `668`, weak_sample_signal

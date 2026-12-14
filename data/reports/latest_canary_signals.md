# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T19:37:41.513804+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0677` n `13`; crypto_alt avg `-0.3171` n `240`; crypto_major avg `-0.2406` n `8`; equity avg `-0.0535` n `169`; fx avg `0.0025` n `6`; index avg `-0.0038` n `27`; metal avg `-0.0073` n `21`; unknown avg `0.518` n `1279`
- 1h: commodity avg `-0.0922` n `13`; crypto_alt avg `-0.2137` n `240`; crypto_major avg `-0.0825` n `8`; equity avg `-0.1553` n `169`; fx avg `0.0071` n `6`; index avg `-0.0283` n `27`; metal avg `-0.0777` n `21`; unknown avg `46.2726` n `1259`
- 4h: commodity avg `-0.134` n `13`; crypto_alt avg `-1.198` n `240`; crypto_major avg `-0.8939` n `8`; equity avg `-1.53` n `169`; fx avg `-0.0272` n `6`; index avg `-0.1597` n `27`; metal avg `-0.2903` n `21`; unknown avg `50.9434` n `1247`
- 24h: commodity avg `-0.0558` n `13`; crypto_alt avg `-1.6578` n `240`; crypto_major avg `-1.5096` n `8`; equity avg `-1.2876` n `169`; fx avg `-0.1176` n `6`; index avg `-0.1074` n `27`; metal avg `-0.9101` n `21`; unknown avg `55.6975` n `1015`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1735`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1205`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1166`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1157`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.112`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1103`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0977`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T03:52:29.150211+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0336` n `13`; crypto_alt avg `-0.0188` n `240`; crypto_major avg `-0.0905` n `8`; equity avg `-0.0818` n `169`; fx avg `-0.0019` n `6`; index avg `-0.0084` n `27`; metal avg `-0.0131` n `21`; unknown avg `-0.037` n `1277`
- 1h: commodity avg `0.0133` n `13`; crypto_alt avg `0.0829` n `240`; crypto_major avg `-0.4656` n `8`; equity avg `-0.0827` n `169`; fx avg `0.0533` n `6`; index avg `-0.0069` n `27`; metal avg `-0.0087` n `21`; unknown avg `-0.2403` n `1259`
- 4h: commodity avg `-0.0979` n `13`; crypto_alt avg `-0.3349` n `240`; crypto_major avg `-0.6229` n `8`; equity avg `-0.3873` n `169`; fx avg `0.1572` n `6`; index avg `-0.134` n `27`; metal avg `0.2593` n `21`; unknown avg `-0.4038` n `1247`
- 24h: commodity avg `-0.4797` n `13`; crypto_alt avg `-4.1519` n `240`; crypto_major avg `-3.8415` n `8`; equity avg `-1.7789` n `169`; fx avg `0.0879` n `6`; index avg `-0.2642` n `27`; metal avg `-0.3898` n `21`; unknown avg `254.5811` n `981`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1612`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1421`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1206`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1198`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1193`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1166`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1067`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1047`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal

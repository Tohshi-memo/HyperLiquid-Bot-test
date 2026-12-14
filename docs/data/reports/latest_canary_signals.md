# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T18:52:43.881066+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.066` n `13`; crypto_alt avg `-0.0792` n `240`; crypto_major avg `0.0158` n `8`; equity avg `0.1187` n `169`; fx avg `-0.0002` n `6`; index avg `0.0074` n `27`; metal avg `-0.0136` n `21`; unknown avg `37.2458` n `1273`
- 1h: commodity avg `0.14` n `13`; crypto_alt avg `-0.0454` n `240`; crypto_major avg `0.1549` n `8`; equity avg `0.5898` n `169`; fx avg `0.0002` n `6`; index avg `0.0654` n `27`; metal avg `0.0126` n `21`; unknown avg `37.8279` n `1259`
- 4h: commodity avg `0.007` n `13`; crypto_alt avg `-1.2083` n `240`; crypto_major avg `-0.4935` n `8`; equity avg `-1.8623` n `169`; fx avg `-0.0438` n `6`; index avg `-0.1581` n `27`; metal avg `-0.3171` n `21`; unknown avg `43.275` n `1247`
- 24h: commodity avg `0.1424` n `13`; crypto_alt avg `-1.5858` n `240`; crypto_major avg `-1.4668` n `8`; equity avg `-1.0146` n `169`; fx avg `-0.1251` n `6`; index avg `-0.0684` n `27`; metal avg `-0.8363` n `21`; unknown avg `46.3834` n `1015`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.173`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1188`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1185`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1165`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1153`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1111`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1099`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0994`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0847`, n `668`, weak_sample_signal

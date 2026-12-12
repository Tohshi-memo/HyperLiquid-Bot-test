# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T03:22:28.391349+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0206` n `13`; crypto_alt avg `-0.1068` n `240`; crypto_major avg `-0.0718` n `8`; equity avg `-0.0096` n `169`; fx avg `0.0125` n `6`; index avg `-0.0031` n `27`; metal avg `-0.0028` n `21`; unknown avg `-0.1015` n `1277`
- 1h: commodity avg `-0.0631` n `13`; crypto_alt avg `0.1612` n `240`; crypto_major avg `0.0702` n `8`; equity avg `0.0164` n `169`; fx avg `0.0159` n `6`; index avg `-0.0036` n `27`; metal avg `0.0082` n `21`; unknown avg `-0.2883` n `1261`
- 4h: commodity avg `-0.0873` n `13`; crypto_alt avg `-0.1676` n `240`; crypto_major avg `0.294` n `8`; equity avg `-0.0274` n `169`; fx avg `0.0276` n `6`; index avg `-0.0128` n `27`; metal avg `0.0044` n `21`; unknown avg `1.9647` n `1251`
- 24h: commodity avg `-1.1645` n `13`; crypto_alt avg `1.0937` n `240`; crypto_major avg `0.5754` n `8`; equity avg `2.2131` n `169`; fx avg `-0.1002` n `6`; index avg `0.2562` n `27`; metal avg `0.713` n `21`; unknown avg `214.518` n `956`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1728`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1154`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1128`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0954`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0948`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0939`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0927`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal

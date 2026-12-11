# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T20:07:33.101219+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0565` n `13`; crypto_alt avg `-0.3543` n `240`; crypto_major avg `-0.1892` n `8`; equity avg `-0.288` n `169`; fx avg `0.0033` n `6`; index avg `-0.044` n `27`; metal avg `-0.0228` n `21`; unknown avg `0.9328` n `1247`
- 1h: commodity avg `-0.1615` n `13`; crypto_alt avg `-0.5392` n `240`; crypto_major avg `-0.4325` n `8`; equity avg `-0.451` n `169`; fx avg `0.001` n `6`; index avg `-0.06` n `27`; metal avg `-0.0903` n `21`; unknown avg `0.6398` n `1249`
- 4h: commodity avg `-0.1624` n `13`; crypto_alt avg `-0.157` n `240`; crypto_major avg `0.0629` n `8`; equity avg `-0.2671` n `169`; fx avg `-0.0124` n `6`; index avg `-0.007` n `27`; metal avg `0.2223` n `21`; unknown avg `0.9759` n `1251`
- 24h: commodity avg `-1.4208` n `13`; crypto_alt avg `-1.149` n `240`; crypto_major avg `-2.6209` n `8`; equity avg `-0.359` n `169`; fx avg `-0.0161` n `6`; index avg `0.0028` n `27`; metal avg `0.0185` n `21`; unknown avg `4.4687` n `998`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1821`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1231`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1189`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.109`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1068`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0839`, n `668`, weak_sample_signal

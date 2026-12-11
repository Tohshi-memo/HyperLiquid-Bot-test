# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T19:52:29.287976+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.038` n `13`; crypto_alt avg `0.0772` n `240`; crypto_major avg `0.062` n `8`; equity avg `0.0079` n `169`; fx avg `0.0089` n `6`; index avg `-0.0001` n `27`; metal avg `0.0053` n `21`; unknown avg `-0.3701` n `1273`
- 1h: commodity avg `-0.0928` n `13`; crypto_alt avg `-0.2008` n `240`; crypto_major avg `-0.2195` n `8`; equity avg `-0.4284` n `169`; fx avg `0.0035` n `6`; index avg `-0.0445` n `27`; metal avg `-0.059` n `21`; unknown avg `2.5803` n `1259`
- 4h: commodity avg `-0.0932` n `13`; crypto_alt avg `0.4615` n `240`; crypto_major avg `0.3518` n `8`; equity avg `0.0499` n `169`; fx avg `-0.0323` n `6`; index avg `0.0538` n `27`; metal avg `0.2561` n `21`; unknown avg `3.3291` n `1247`
- 24h: commodity avg `-1.386` n `13`; crypto_alt avg `-0.8621` n `240`; crypto_major avg `-2.5034` n `8`; equity avg `-0.1599` n `169`; fx avg `-0.0695` n `6`; index avg `0.0272` n `27`; metal avg `0.0065` n `21`; unknown avg `165.5123` n `1000`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1814`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1223`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1185`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1091`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.107`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1067`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1058`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0924`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0845`, n `668`, weak_sample_signal

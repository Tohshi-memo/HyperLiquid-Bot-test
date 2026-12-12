# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T14:37:33.614317+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.001` n `13`; crypto_alt avg `0.1262` n `240`; crypto_major avg `0.077` n `8`; equity avg `0.0154` n `169`; fx avg `0.0005` n `6`; index avg `0.0008` n `27`; metal avg `0.0078` n `21`; unknown avg `0.0658` n `1275`
- 1h: commodity avg `0.0354` n `13`; crypto_alt avg `0.4388` n `240`; crypto_major avg `0.328` n `8`; equity avg `0.1237` n `169`; fx avg `0.0006` n `6`; index avg `0.0102` n `27`; metal avg `0.0228` n `21`; unknown avg `0.4951` n `1261`
- 4h: commodity avg `0.0479` n `13`; crypto_alt avg `0.0919` n `240`; crypto_major avg `0.6043` n `8`; equity avg `0.2739` n `169`; fx avg `0.0065` n `6`; index avg `0.0187` n `27`; metal avg `0.0281` n `21`; unknown avg `18.6676` n `1227`
- 24h: commodity avg `-0.3036` n `13`; crypto_alt avg `0.7802` n `240`; crypto_major avg `3.1011` n `8`; equity avg `1.6851` n `169`; fx avg `-0.068` n `6`; index avg `0.1663` n `27`; metal avg `0.2287` n `21`; unknown avg `0.9796` n `1107`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1663`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1241`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0981`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0958`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0942`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal

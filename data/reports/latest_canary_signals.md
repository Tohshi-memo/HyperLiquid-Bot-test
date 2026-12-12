# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T04:52:28.210810+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.009` n `13`; crypto_alt avg `0.1208` n `240`; crypto_major avg `0.2916` n `8`; equity avg `0.101` n `169`; fx avg `0.0012` n `6`; index avg `0.0109` n `27`; metal avg `-0.0014` n `21`; unknown avg `0.0469` n `1275`
- 1h: commodity avg `0.0081` n `13`; crypto_alt avg `0.1854` n `240`; crypto_major avg `0.5092` n `8`; equity avg `0.0642` n `169`; fx avg `0.0017` n `6`; index avg `0.0017` n `27`; metal avg `-0.0055` n `21`; unknown avg `-0.2033` n `1243`
- 4h: commodity avg `-0.0851` n `13`; crypto_alt avg `0.4064` n `240`; crypto_major avg `0.7205` n `8`; equity avg `0.1733` n `169`; fx avg `0.0094` n `6`; index avg `-0.0012` n `27`; metal avg `-0.029` n `21`; unknown avg `-0.2354` n `1241`
- 24h: commodity avg `-1.1111` n `13`; crypto_alt avg `0.9849` n `240`; crypto_major avg `0.8293` n `8`; equity avg `2.1861` n `169`; fx avg `-0.0777` n `6`; index avg `0.2727` n `27`; metal avg `0.677` n `21`; unknown avg `479.942` n `950`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1716`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1163`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.111`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1108`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1102`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.109`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.095`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.093`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0923`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0914`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T18:52:39.158965+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0309` n `13`; crypto_alt avg `-0.2119` n `240`; crypto_major avg `-0.0636` n `8`; equity avg `-0.0424` n `169`; fx avg `0.0028` n `6`; index avg `-0.0022` n `27`; metal avg `-0.0064` n `21`; unknown avg `0.8747` n `1273`
- 1h: commodity avg `-0.0388` n `13`; crypto_alt avg `-0.4035` n `240`; crypto_major avg `-0.3227` n `8`; equity avg `0.0412` n `169`; fx avg `0.0107` n `6`; index avg `0.0058` n `27`; metal avg `0.086` n `21`; unknown avg `0.5` n `1259`
- 4h: commodity avg `0.1142` n `13`; crypto_alt avg `1.0373` n `240`; crypto_major avg `1.2309` n `8`; equity avg `0.9073` n `169`; fx avg `-0.0343` n `6`; index avg `0.1419` n `27`; metal avg `0.2145` n `21`; unknown avg `2.5789` n `1245`
- 24h: commodity avg `-1.3684` n `13`; crypto_alt avg `-0.5392` n `240`; crypto_major avg `-1.9406` n `8`; equity avg `0.5272` n `169`; fx avg `-0.1125` n `6`; index avg `0.0788` n `27`; metal avg `-0.0422` n `21`; unknown avg `6.644` n `998`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1803`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1192`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1159`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1108`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1085`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1064`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0939`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0827`, n `668`, weak_sample_signal

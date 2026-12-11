# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T23:22:26.994197+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0072` n `13`; crypto_alt avg `0.1653` n `240`; crypto_major avg `0.1838` n `8`; equity avg `0.1199` n `169`; fx avg `-0.0005` n `6`; index avg `0.003` n `27`; metal avg `0.0073` n `21`; unknown avg `0.0721` n `1275`
- 1h: commodity avg `-0.0107` n `13`; crypto_alt avg `0.4477` n `240`; crypto_major avg `0.3713` n `8`; equity avg `0.2183` n `169`; fx avg `-0.0362` n `6`; index avg `0.0166` n `27`; metal avg `-0.0061` n `21`; unknown avg `-0.1124` n `1255`
- 4h: commodity avg `-0.1202` n `13`; crypto_alt avg `0.4239` n `240`; crypto_major avg `0.891` n `8`; equity avg `0.4258` n `169`; fx avg `-0.045` n `6`; index avg `0.0145` n `27`; metal avg `0.0984` n `21`; unknown avg `0.153` n `1167`
- 24h: commodity avg `-1.3687` n `13`; crypto_alt avg `0.9002` n `240`; crypto_major avg `-0.2547` n `8`; equity avg `1.4403` n `169`; fx avg `-0.0732` n `6`; index avg `0.136` n `27`; metal avg `0.3317` n `21`; unknown avg `368.7625` n `956`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1748`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1165`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1161`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1137`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1107`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.11`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T13:07:27.918936+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0037` n `13`; crypto_alt avg `-0.0183` n `240`; crypto_major avg `0.0708` n `8`; equity avg `-0.0043` n `169`; fx avg `0.0036` n `6`; index avg `-0.0029` n `27`; metal avg `-0.0023` n `21`; unknown avg `0.5114` n `1261`
- 1h: commodity avg `-0.0042` n `13`; crypto_alt avg `-0.1334` n `240`; crypto_major avg `0.1197` n `8`; equity avg `0.0526` n `169`; fx avg `0.0079` n `6`; index avg `-0.0023` n `27`; metal avg `-0.008` n `21`; unknown avg `158.7867` n `1259`
- 4h: commodity avg `0.1205` n `13`; crypto_alt avg `-0.4549` n `240`; crypto_major avg `0.0889` n `8`; equity avg `0.1364` n `169`; fx avg `-0.0014` n `6`; index avg `0.0044` n `27`; metal avg `0.0025` n `21`; unknown avg `193.1463` n `1231`
- 24h: commodity avg `-0.7345` n `13`; crypto_alt avg `-0.5234` n `240`; crypto_major avg `1.4071` n `8`; equity avg `0.5622` n `169`; fx avg `-0.1259` n `6`; index avg `0.1317` n `27`; metal avg `0.0106` n `21`; unknown avg `3.6727` n `1107`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1689`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1411`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1238`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1163`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.112`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0978`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T12:52:30.881821+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0062` n `13`; crypto_alt avg `0.0234` n `240`; crypto_major avg `0.1952` n `8`; equity avg `0.0913` n `169`; fx avg `-0.0006` n `6`; index avg `0.0056` n `27`; metal avg `0.0078` n `21`; unknown avg `1.266` n `1275`
- 1h: commodity avg `0.0005` n `13`; crypto_alt avg `-0.105` n `240`; crypto_major avg `0.0294` n `8`; equity avg `0.0484` n `169`; fx avg `0.005` n `6`; index avg `-0.0036` n `27`; metal avg `-0.01` n `21`; unknown avg `0.1187` n `1243`
- 4h: commodity avg `0.1134` n `13`; crypto_alt avg `-0.4027` n `240`; crypto_major avg `0.2491` n `8`; equity avg `0.1775` n `169`; fx avg `-0.0031` n `6`; index avg `0.0085` n `27`; metal avg `0.0076` n `21`; unknown avg `0.0353` n `1227`
- 24h: commodity avg `-0.5816` n `13`; crypto_alt avg `-0.3799` n `240`; crypto_major avg `1.3107` n `8`; equity avg `0.4832` n `169`; fx avg `-0.1224` n `6`; index avg `0.1171` n `27`; metal avg `0.0222` n `21`; unknown avg `3.6775` n `1107`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1688`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1356`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1234`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.116`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1117`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.102`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0956`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0927`, n `668`, weak_sample_signal

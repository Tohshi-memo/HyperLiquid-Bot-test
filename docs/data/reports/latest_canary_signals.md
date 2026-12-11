# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T11:37:36.092818+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0438` n `13`; crypto_alt avg `0.0748` n `240`; crypto_major avg `0.0527` n `8`; equity avg `0.1785` n `169`; fx avg `0.0006` n `6`; index avg `0.0196` n `27`; metal avg `0.0571` n `21`; unknown avg `5.3977` n `1273`
- 1h: commodity avg `0.0333` n `13`; crypto_alt avg `0.3403` n `240`; crypto_major avg `0.1324` n `8`; equity avg `0.4202` n `169`; fx avg `-0.0207` n `6`; index avg `0.0497` n `27`; metal avg `0.1057` n `21`; unknown avg `0.2717` n `1261`
- 4h: commodity avg `-0.1402` n `13`; crypto_alt avg `1.1337` n `240`; crypto_major avg `0.5031` n `8`; equity avg `1.9143` n `169`; fx avg `0.0312` n `6`; index avg `0.2196` n `27`; metal avg `0.486` n `21`; unknown avg `220.8881` n `1148`
- 24h: commodity avg `-0.5102` n `13`; crypto_alt avg `-1.3586` n `240`; crypto_major avg `-2.4807` n `8`; equity avg `-2.642` n `169`; fx avg `-0.1119` n `6`; index avg `-0.42` n `27`; metal avg `-0.5988` n `21`; unknown avg `0.1167` n `1000`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.151`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1395`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1197`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.112`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1011`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.095`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal

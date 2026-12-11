# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T02:07:25.634027+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1384` n `13`; crypto_alt avg `-0.0381` n `240`; crypto_major avg `-0.2228` n `8`; equity avg `0.0535` n `169`; fx avg `-0.0231` n `6`; index avg `0.0014` n `27`; metal avg `-0.0911` n `21`; unknown avg `0.0469` n `1256`
- 1h: commodity avg `-0.0617` n `13`; crypto_alt avg `-0.3193` n `240`; crypto_major avg `-0.5781` n `8`; equity avg `-0.5833` n `169`; fx avg `0.021` n `6`; index avg `-0.0844` n `27`; metal avg `-0.2433` n `21`; unknown avg `-0.2623` n `1254`
- 4h: commodity avg `-0.2259` n `13`; crypto_alt avg `-0.5101` n `240`; crypto_major avg `-0.8885` n `8`; equity avg `-1.271` n `169`; fx avg `0.0433` n `6`; index avg `-0.1641` n `27`; metal avg `-0.3799` n `21`; unknown avg `1.0006` n `1204`
- 24h: commodity avg `-0.0679` n `13`; crypto_alt avg `-1.2173` n `240`; crypto_major avg `-2.8173` n `8`; equity avg `-4.0645` n `169`; fx avg `-0.1222` n `6`; index avg `-0.4952` n `27`; metal avg `-1.0403` n `21`; unknown avg `577.2572` n `1010`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1862`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1596`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.143`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1099`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0988`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0842`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal

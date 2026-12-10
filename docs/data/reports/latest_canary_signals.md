# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T21:07:32.106220+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0299` n `13`; crypto_alt avg `-0.0433` n `240`; crypto_major avg `-0.0269` n `8`; equity avg `-0.355` n `169`; fx avg `0.0451` n `6`; index avg `-0.0251` n `27`; metal avg `-0.0354` n `21`; unknown avg `0.3502` n `1222`
- 1h: commodity avg `-0.0344` n `13`; crypto_alt avg `-0.6098` n `240`; crypto_major avg `-0.6893` n `8`; equity avg `-0.553` n `169`; fx avg `0.0537` n `6`; index avg `-0.044` n `27`; metal avg `-0.0722` n `21`; unknown avg `0.7643` n `1188`
- 4h: commodity avg `0.0523` n `13`; crypto_alt avg `-0.6567` n `240`; crypto_major avg `-0.8497` n `8`; equity avg `-1.5955` n `169`; fx avg `-0.0844` n `6`; index avg `-0.1699` n `27`; metal avg `-0.3788` n `21`; unknown avg `3.1939` n `1180`
- 24h: commodity avg `0.129` n `13`; crypto_alt avg `-1.0254` n `240`; crypto_major avg `-3.2636` n `8`; equity avg `-3.8854` n `169`; fx avg `-0.1567` n `6`; index avg `-0.4938` n `27`; metal avg `-1.352` n `21`; unknown avg `558.8183` n `1044`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1724`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1455`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.129`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1044`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0939`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0809`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0775`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0765`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0695`, n `668`, weak_sample_signal

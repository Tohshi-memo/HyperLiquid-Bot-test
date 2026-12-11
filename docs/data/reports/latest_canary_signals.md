# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T04:07:30.301980+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0157` n `13`; crypto_alt avg `0.2323` n `240`; crypto_major avg `0.2879` n `8`; equity avg `0.0021` n `169`; fx avg `-0.01` n `6`; index avg `-0.003` n `27`; metal avg `-0.0126` n `21`; unknown avg `-0.0482` n `1242`
- 1h: commodity avg `-0.0055` n `13`; crypto_alt avg `0.2576` n `240`; crypto_major avg `0.1658` n `8`; equity avg `0.2226` n `169`; fx avg `-0.0354` n `6`; index avg `0.0113` n `27`; metal avg `0.0081` n `21`; unknown avg `0.9435` n `1240`
- 4h: commodity avg `-0.2237` n `13`; crypto_alt avg `-0.0174` n `240`; crypto_major avg `0.1692` n `8`; equity avg `0.115` n `169`; fx avg `0.0028` n `6`; index avg `-0.0354` n `27`; metal avg `-0.2063` n `21`; unknown avg `3.3337` n `1244`
- 24h: commodity avg `-0.0954` n `13`; crypto_alt avg `-2.2781` n `240`; crypto_major avg `-3.189` n `8`; equity avg `-4.2794` n `169`; fx avg `-0.1414` n `6`; index avg `-0.5803` n `27`; metal avg `-1.3389` n `21`; unknown avg `581.2668` n `1004`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1897`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1593`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1392`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1265`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.117`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1035`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1002`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0833`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0753`, n `668`, weak_sample_signal

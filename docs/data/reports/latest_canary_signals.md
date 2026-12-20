# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T10:52:32.105562+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0105` n `13`; crypto_alt avg `-0.1094` n `240`; crypto_major avg `-0.086` n `8`; equity avg `-0.017` n `170`; fx avg `0.0` n `6`; index avg `-0.002` n `27`; metal avg `-0.0023` n `21`; unknown avg `0.9318` n `1291`
- 1h: commodity avg `-0.0337` n `13`; crypto_alt avg `-0.2538` n `240`; crypto_major avg `-0.1419` n `8`; equity avg `-0.1304` n `170`; fx avg `0.0029` n `6`; index avg `-0.0096` n `27`; metal avg `0.0029` n `21`; unknown avg `0.7981` n `1273`
- 4h: commodity avg `0.0223` n `13`; crypto_alt avg `-0.326` n `240`; crypto_major avg `0.0254` n `8`; equity avg `-0.2732` n `170`; fx avg `0.0029` n `6`; index avg `-0.0079` n `27`; metal avg `0.0056` n `21`; unknown avg `1.1054` n `1226`
- 24h: commodity avg `0.0178` n `13`; crypto_alt avg `-1.0965` n `240`; crypto_major avg `-0.8207` n `8`; equity avg `-0.5206` n `170`; fx avg `-0.0066` n `6`; index avg `-0.0346` n `27`; metal avg `-0.0368` n `21`; unknown avg `0.4871` n `982`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1192`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0773`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0648`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0635`, n `668`, weak_sample_signal

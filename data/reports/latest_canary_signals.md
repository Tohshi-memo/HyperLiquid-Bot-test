# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T01:52:30.772224+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0063` n `13`; crypto_alt avg `-0.2943` n `240`; crypto_major avg `-0.2066` n `8`; equity avg `-0.45` n `169`; fx avg `0.0165` n `6`; index avg `-0.0517` n `27`; metal avg `-0.0949` n `21`; unknown avg `-0.6489` n `1272`
- 1h: commodity avg `0.076` n `13`; crypto_alt avg `-0.2105` n `240`; crypto_major avg `-0.3719` n `8`; equity avg `-0.8234` n `169`; fx avg `0.0568` n `6`; index avg `-0.1366` n `27`; metal avg `-0.2164` n `21`; unknown avg `-0.7055` n `1260`
- 4h: commodity avg `-0.1326` n `13`; crypto_alt avg `-0.3441` n `240`; crypto_major avg `-0.4052` n `8`; equity avg `-1.1513` n `169`; fx avg `0.0859` n `6`; index avg `-0.1402` n `27`; metal avg `-0.2506` n `21`; unknown avg `302.1144` n `1198`
- 24h: commodity avg `0.1975` n `13`; crypto_alt avg `-0.834` n `240`; crypto_major avg `-2.239` n `8`; equity avg `-3.7424` n `169`; fx avg `-0.0957` n `6`; index avg `-0.4345` n `27`; metal avg `-0.9047` n `21`; unknown avg `574.5706` n `1014`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1836`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1574`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1417`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.107`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0911`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T05:07:32.889690+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0916` n `13`; crypto_alt avg `-0.1391` n `240`; crypto_major avg `-0.0068` n `8`; equity avg `0.039` n `169`; fx avg `0.0114` n `6`; index avg `-0.0053` n `27`; metal avg `0.0454` n `21`; unknown avg `5.2021` n `1258`
- 1h: commodity avg `-0.1337` n `13`; crypto_alt avg `0.097` n `240`; crypto_major avg `0.0311` n `8`; equity avg `-0.0829` n `169`; fx avg `0.0113` n `6`; index avg `-0.0247` n `27`; metal avg `0.0885` n `21`; unknown avg `2.7487` n `1246`
- 4h: commodity avg `-0.3003` n `13`; crypto_alt avg `-0.4207` n `240`; crypto_major avg `-0.6298` n `8`; equity avg `-0.2318` n `169`; fx avg `0.0021` n `6`; index avg `-0.0987` n `27`; metal avg `-0.1863` n `21`; unknown avg `1.8478` n `1232`
- 24h: commodity avg `-0.264` n `13`; crypto_alt avg `-2.5655` n `240`; crypto_major avg `-3.2633` n `8`; equity avg `-4.197` n `169`; fx avg `-0.1293` n `6`; index avg `-0.5681` n `27`; metal avg `-1.3664` n `21`; unknown avg `584.5035` n `998`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1867`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.16`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1377`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1344`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1203`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1121`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1014`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0765`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T17:22:32.270909+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0212` n `13`; crypto_alt avg `0.3192` n `240`; crypto_major avg `0.3007` n `8`; equity avg `0.0584` n `206`; fx avg `-0.0026` n `6`; index avg `0.0067` n `27`; metal avg `0.0102` n `21`; unknown avg `4.1372` n `1412`
- 1h: commodity avg `-0.0496` n `13`; crypto_alt avg `0.2606` n `240`; crypto_major avg `0.4222` n `8`; equity avg `-0.0694` n `206`; fx avg `-0.0574` n `6`; index avg `-0.0098` n `27`; metal avg `-0.0139` n `21`; unknown avg `2.9273` n `1386`
- 4h: commodity avg `-0.0228` n `13`; crypto_alt avg `-0.0581` n `240`; crypto_major avg `0.2613` n `8`; equity avg `-0.6584` n `206`; fx avg `-0.0927` n `6`; index avg `-0.0633` n `27`; metal avg `-0.3758` n `21`; unknown avg `1.8486` n `1366`
- 24h: commodity avg `-0.06` n `13`; crypto_alt avg `1.5987` n `240`; crypto_major avg `-0.4103` n `8`; equity avg `0.1488` n `206`; fx avg `-0.1546` n `6`; index avg `-0.0034` n `27`; metal avg `-0.0208` n `21`; unknown avg `0.9282` n `1132`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.136`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1299`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1293`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1128`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1122`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1034`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal

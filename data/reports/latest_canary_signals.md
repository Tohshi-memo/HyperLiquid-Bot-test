# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T20:37:42.340501+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0131` n `13`; crypto_alt avg `-0.1708` n `240`; crypto_major avg `-0.1386` n `8`; equity avg `0.0988` n `206`; fx avg `-0.0007` n `6`; index avg `0.0058` n `27`; metal avg `0.0117` n `21`; unknown avg `8.6965` n `1486`
- 1h: commodity avg `-0.0119` n `13`; crypto_alt avg `0.241` n `240`; crypto_major avg `0.3229` n `8`; equity avg `0.2647` n `206`; fx avg `0.004` n `6`; index avg `0.0196` n `27`; metal avg `0.0746` n `21`; unknown avg `13.3445` n `1438`
- 4h: commodity avg `-0.2482` n `13`; crypto_alt avg `-0.7025` n `240`; crypto_major avg `-0.9974` n `8`; equity avg `-0.5641` n `206`; fx avg `-0.0396` n `6`; index avg `-0.0369` n `27`; metal avg `-0.1736` n `21`; unknown avg `27.1721` n `1336`
- 24h: commodity avg `-0.427` n `13`; crypto_alt avg `0.2134` n `240`; crypto_major avg `-1.7142` n `8`; equity avg `-0.9177` n `206`; fx avg `-0.1978` n `6`; index avg `-0.0855` n `27`; metal avg `-0.2626` n `21`; unknown avg `1.0314` n `1116`

## Correlations

- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1374`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1349`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1207`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1194`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1175`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1014`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0833`, n `668`, weak_sample_signal

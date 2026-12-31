# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T11:22:35.295472+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.0` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0271` n `13`; crypto_alt avg `0.0758` n `240`; crypto_major avg `0.2347` n `8`; equity avg `-0.0455` n `209`; fx avg `0.0025` n `6`; index avg `-0.0072` n `27`; metal avg `0.0091` n `21`; unknown avg `-0.0524` n `1509`
- 1h: commodity avg `0.0333` n `13`; crypto_alt avg `-0.1121` n `240`; crypto_major avg `0.4385` n `8`; equity avg `0.0359` n `209`; fx avg `-0.0407` n `6`; index avg `0.0091` n `27`; metal avg `0.0039` n `21`; unknown avg `2.8917` n `1483`
- 4h: commodity avg `0.3222` n `13`; crypto_alt avg `-0.1652` n `240`; crypto_major avg `0.1344` n `8`; equity avg `-0.0166` n `209`; fx avg `0.0455` n `6`; index avg `0.0008` n `27`; metal avg `-0.1352` n `21`; unknown avg `4.0537` n `1423`
- 24h: commodity avg `0.9177` n `13`; crypto_alt avg `1.4866` n `240`; crypto_major avg `2.816` n `8`; equity avg `-1.258` n `209`; fx avg `-0.0416` n `6`; index avg `-0.1731` n `27`; metal avg `0.9844` n `21`; unknown avg `16.3621` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1638`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1627`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1389`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1362`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1186`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1168`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.097`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T19:52:38.520291+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0004` n `13`; crypto_alt avg `-0.1351` n `240`; crypto_major avg `-0.1022` n `8`; equity avg `0.0354` n `168`; fx avg `0.0076` n `6`; index avg `0.0124` n `27`; metal avg `0.0258` n `21`; unknown avg `1.6608` n `1266`
- 1h: commodity avg `-0.0064` n `13`; crypto_alt avg `-0.4699` n `240`; crypto_major avg `-0.2673` n `8`; equity avg `0.2177` n `168`; fx avg `0.0059` n `6`; index avg `0.0222` n `27`; metal avg `0.0246` n `21`; unknown avg `9.7084` n `1260`
- 4h: commodity avg `-0.1825` n `13`; crypto_alt avg `-0.149` n `240`; crypto_major avg `-0.064` n `8`; equity avg `0.6419` n `168`; fx avg `0.0303` n `6`; index avg `0.0593` n `27`; metal avg `0.069` n `21`; unknown avg `26.1216` n `1218`
- 24h: commodity avg `1.2811` n `13`; crypto_alt avg `3.5722` n `240`; crypto_major avg `3.6849` n `8`; equity avg `3.1185` n `168`; fx avg `0.1014` n `6`; index avg `0.2375` n `27`; metal avg `0.0804` n `21`; unknown avg `46.518` n `1086`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0872`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0699`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0673`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0539`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0531`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0518`, n `668`, weak_sample_signal

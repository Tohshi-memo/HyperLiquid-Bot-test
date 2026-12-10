# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T11:22:27.493689+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0152` n `13`; crypto_alt avg `0.4221` n `240`; crypto_major avg `0.6212` n `8`; equity avg `0.5758` n `169`; fx avg `-0.0025` n `6`; index avg `0.0679` n `27`; metal avg `0.1865` n `21`; unknown avg `0.8975` n `1272`
- 1h: commodity avg `-0.1164` n `13`; crypto_alt avg `0.4821` n `240`; crypto_major avg `0.6397` n `8`; equity avg `0.8181` n `169`; fx avg `-0.0012` n `6`; index avg `0.0906` n `27`; metal avg `0.2081` n `21`; unknown avg `1.0388` n `1260`
- 4h: commodity avg `0.0073` n `13`; crypto_alt avg `-0.6521` n `240`; crypto_major avg `-0.5322` n `8`; equity avg `0.5044` n `169`; fx avg `0.0246` n `6`; index avg `0.054` n `27`; metal avg `0.1465` n `21`; unknown avg `67.3809` n `1218`
- 24h: commodity avg `-0.2211` n `13`; crypto_alt avg `1.2307` n `240`; crypto_major avg `0.435` n `8`; equity avg `2.7153` n `169`; fx avg `0.0168` n `6`; index avg `0.1761` n `27`; metal avg `0.1312` n `21`; unknown avg `83.139` n `1072`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1464`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0963`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0768`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0655`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0601`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.054`, n `668`, weak_sample_signal

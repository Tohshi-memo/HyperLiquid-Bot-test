# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T21:07:35.416993+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0004` n `13`; crypto_alt avg `0.3392` n `240`; crypto_major avg `0.2192` n `8`; equity avg `0.1604` n `206`; fx avg `0.0001` n `6`; index avg `0.0055` n `27`; metal avg `-0.0001` n `21`; unknown avg `0.9964` n `1320`
- 1h: commodity avg `0.0257` n `13`; crypto_alt avg `0.1314` n `240`; crypto_major avg `0.1997` n `8`; equity avg `0.0228` n `206`; fx avg `0.0038` n `6`; index avg `-0.0026` n `27`; metal avg `0.0504` n `21`; unknown avg `0.237` n `1320`
- 4h: commodity avg `-0.2208` n `13`; crypto_alt avg `-0.5036` n `240`; crypto_major avg `-0.8251` n `8`; equity avg `-0.5444` n `206`; fx avg `-0.0227` n `6`; index avg `-0.0349` n `27`; metal avg `-0.1585` n `21`; unknown avg `0.7225` n `1194`
- 24h: commodity avg `-0.3658` n `13`; crypto_alt avg `0.4345` n `240`; crypto_major avg `-1.5905` n `8`; equity avg `-1.1023` n `206`; fx avg `-0.1959` n `6`; index avg `-0.1088` n `27`; metal avg `-0.2539` n `21`; unknown avg `0.4796` n `1128`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1406`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1362`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1224`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1053`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1015`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0889`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal

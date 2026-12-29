# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T21:52:35.462596+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0211` n `13`; crypto_alt avg `0.0843` n `240`; crypto_major avg `0.1411` n `8`; equity avg `-0.0266` n `206`; fx avg `0.0008` n `6`; index avg `0.0016` n `27`; metal avg `0.006` n `21`; unknown avg `0.831` n `1508`
- 1h: commodity avg `0.0121` n `13`; crypto_alt avg `0.4116` n `240`; crypto_major avg `0.1729` n `8`; equity avg `0.105` n `206`; fx avg `-0.0055` n `6`; index avg `0.0064` n `27`; metal avg `0.026` n `21`; unknown avg `1.8035` n `1308`
- 4h: commodity avg `-0.1524` n `13`; crypto_alt avg `-0.2367` n `240`; crypto_major avg `-0.1935` n `8`; equity avg `-0.5209` n `206`; fx avg `-0.0135` n `6`; index avg `-0.0354` n `27`; metal avg `-0.0547` n `21`; unknown avg `2.274` n `1194`
- 24h: commodity avg `-0.2972` n `13`; crypto_alt avg `0.5808` n `240`; crypto_major avg `-1.4666` n `8`; equity avg `-1.1453` n `206`; fx avg `-0.2147` n `6`; index avg `-0.1031` n `27`; metal avg `-0.2192` n `21`; unknown avg `0.6514` n `1128`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1515`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1366`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1328`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1201`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1037`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0893`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0833`, n `668`, weak_sample_signal

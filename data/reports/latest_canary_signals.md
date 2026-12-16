# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T22:52:27.386311+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0115` n `13`; crypto_alt avg `-0.2354` n `240`; crypto_major avg `-0.3738` n `8`; equity avg `-0.004` n `170`; fx avg `-0.0013` n `6`; index avg `0.0073` n `27`; metal avg `-0.0184` n `21`; unknown avg `1.0758` n `1272`
- 1h: commodity avg `0.059` n `13`; crypto_alt avg `0.2589` n `240`; crypto_major avg `0.2103` n `8`; equity avg `0.1286` n `170`; fx avg `0.0025` n `6`; index avg `0.0232` n `27`; metal avg `-0.0149` n `21`; unknown avg `-0.0363` n `1250`
- 4h: commodity avg `0.1641` n `13`; crypto_alt avg `0.4133` n `240`; crypto_major avg `0.6411` n `8`; equity avg `1.0039` n `170`; fx avg `0.0221` n `6`; index avg `0.0974` n `27`; metal avg `0.1877` n `21`; unknown avg `1.6025` n `1196`
- 24h: commodity avg `0.8936` n `13`; crypto_alt avg `-0.6883` n `240`; crypto_major avg `-1.8949` n `8`; equity avg `3.6177` n `170`; fx avg `-0.011` n `6`; index avg `0.3977` n `27`; metal avg `-0.2794` n `21`; unknown avg `1.9888` n `1125`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1562`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0842`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0683`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0627`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0563`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0561`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0484`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0437`, n `668`, weak_sample_signal

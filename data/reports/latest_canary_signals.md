# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T20:07:33.372059+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.021` n `13`; crypto_alt avg `-0.0669` n `240`; crypto_major avg `-0.013` n `8`; equity avg `0.0159` n `170`; fx avg `0.0082` n `6`; index avg `0.0051` n `27`; metal avg `-0.0061` n `21`; unknown avg `0.9102` n `1247`
- 1h: commodity avg `0.0359` n `13`; crypto_alt avg `-0.1881` n `240`; crypto_major avg `-0.1699` n `8`; equity avg `0.1692` n `170`; fx avg `0.0339` n `6`; index avg `0.0341` n `27`; metal avg `0.0683` n `21`; unknown avg `0.7206` n `1247`
- 4h: commodity avg `0.1365` n `13`; crypto_alt avg `1.2506` n `240`; crypto_major avg `0.8095` n `8`; equity avg `0.8212` n `170`; fx avg `0.042` n `6`; index avg `0.1429` n `27`; metal avg `0.2305` n `21`; unknown avg `251.8938` n `1244`
- 24h: commodity avg `0.2606` n `13`; crypto_alt avg `5.8896` n `240`; crypto_major avg `5.5688` n `8`; equity avg `5.2448` n `170`; fx avg `-0.1014` n `6`; index avg `0.5098` n `27`; metal avg `0.8429` n `21`; unknown avg `289.1398` n `1096`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.195`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1876`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1789`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1633`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1577`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1459`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0773`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.067`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0628`, n `668`, weak_sample_signal

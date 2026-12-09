# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T11:22:41.296184+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.22` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0002` n `13`; crypto_alt avg `-0.2136` n `240`; crypto_major avg `-0.3044` n `8`; equity avg `-0.0354` n `169`; fx avg `-0.0156` n `6`; index avg `0.0003` n `27`; metal avg `-0.0111` n `21`; unknown avg `0.3582` n `1272`
- 1h: commodity avg `-0.0392` n `13`; crypto_alt avg `-0.4673` n `240`; crypto_major avg `-0.5877` n `8`; equity avg `0.1192` n `169`; fx avg `-0.0156` n `6`; index avg `0.0125` n `27`; metal avg `0.0218` n `21`; unknown avg `1.1378` n `1258`
- 4h: commodity avg `-0.257` n `13`; crypto_alt avg `-0.4546` n `240`; crypto_major avg `0.2158` n `8`; equity avg `0.0159` n `169`; fx avg `0.0274` n `6`; index avg `0.0032` n `27`; metal avg `0.0729` n `21`; unknown avg `66.9452` n `1152`
- 24h: commodity avg `-0.4385` n `13`; crypto_alt avg `-1.9963` n `240`; crypto_major avg `0.1705` n `8`; equity avg `-1.6893` n `169`; fx avg `0.1113` n `6`; index avg `-0.1038` n `27`; metal avg `-0.063` n `21`; unknown avg `0.4287` n `1080`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1794`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1137`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1083`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0888`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.071`, n `668`, weak_sample_signal

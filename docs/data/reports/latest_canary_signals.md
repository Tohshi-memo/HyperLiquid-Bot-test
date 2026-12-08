# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T06:37:24.561596+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0388` n `13`; crypto_alt avg `-0.017` n `240`; crypto_major avg `0.072` n `8`; equity avg `0.1324` n `169`; fx avg `-0.0016` n `6`; index avg `-0.0136` n `27`; metal avg `0.0228` n `21`; unknown avg `0.1657` n `1272`
- 1h: commodity avg `-0.0008` n `13`; crypto_alt avg `0.6774` n `240`; crypto_major avg `0.5543` n `8`; equity avg `0.4683` n `169`; fx avg `0.0215` n `6`; index avg `0.0255` n `27`; metal avg `0.0669` n `21`; unknown avg `1.0338` n `1238`
- 4h: commodity avg `0.0844` n `13`; crypto_alt avg `1.0105` n `240`; crypto_major avg `0.6607` n `8`; equity avg `0.7696` n `169`; fx avg `0.0837` n `6`; index avg `0.0648` n `27`; metal avg `-0.0612` n `21`; unknown avg `0.4664` n `1218`
- 24h: commodity avg `-1.04` n `13`; crypto_alt avg `0.7242` n `240`; crypto_major avg `-1.9813` n `8`; equity avg `3.5317` n `169`; fx avg `0.1271` n `6`; index avg `0.0758` n `27`; metal avg `-0.0843` n `21`; unknown avg `174.0938` n `1000`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1337`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1225`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1173`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1108`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1054`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1005`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1003`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.095`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal

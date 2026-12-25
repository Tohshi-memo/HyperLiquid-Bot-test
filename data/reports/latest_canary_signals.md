# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T07:22:35.637488+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0166` n `13`; crypto_alt avg `0.0801` n `240`; crypto_major avg `-0.0013` n `8`; equity avg `-0.0409` n `198`; fx avg `0.0061` n `6`; index avg `-0.0031` n `27`; metal avg `0.0007` n `21`; unknown avg `-0.0873` n `1366`
- 1h: commodity avg `0.0538` n `13`; crypto_alt avg `-0.0144` n `240`; crypto_major avg `0.0097` n `8`; equity avg `-0.0673` n `198`; fx avg `-0.0032` n `6`; index avg `-0.0137` n `27`; metal avg `0.0053` n `21`; unknown avg `-0.2974` n `1346`
- 4h: commodity avg `0.0414` n `13`; crypto_alt avg `0.4555` n `240`; crypto_major avg `0.6397` n `8`; equity avg `-0.0177` n `198`; fx avg `0.0074` n `6`; index avg `-0.0213` n `27`; metal avg `0.0218` n `21`; unknown avg `1.4254` n `1312`
- 24h: commodity avg `-0.3467` n `13`; crypto_alt avg `2.002` n `240`; crypto_major avg `2.2168` n `8`; equity avg `0.4556` n `198`; fx avg `0.0227` n `6`; index avg `-0.0159` n `27`; metal avg `-0.0888` n `21`; unknown avg `177.4452` n `1126`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.13`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.077`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0724`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.063`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0612`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal

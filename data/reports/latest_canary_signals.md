# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T07:37:26.576027+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1385` n `13`; crypto_alt avg `0.0918` n `240`; crypto_major avg `0.2062` n `8`; equity avg `0.0237` n `169`; fx avg `0.0031` n `6`; index avg `-0.0036` n `27`; metal avg `-0.0499` n `21`; unknown avg `2.1622` n `1272`
- 1h: commodity avg `0.0867` n `13`; crypto_alt avg `-0.3494` n `240`; crypto_major avg `-0.573` n `8`; equity avg `-0.0144` n `169`; fx avg `0.0046` n `6`; index avg `0.0066` n `27`; metal avg `-0.0569` n `21`; unknown avg `1.3338` n `1256`
- 4h: commodity avg `0.1398` n `13`; crypto_alt avg `0.8411` n `240`; crypto_major avg `0.5077` n `8`; equity avg `0.6825` n `169`; fx avg `0.0474` n `6`; index avg `0.0924` n `27`; metal avg `-0.0691` n `21`; unknown avg `0.5296` n `1220`
- 24h: commodity avg `-0.8672` n `13`; crypto_alt avg `0.3481` n `240`; crypto_major avg `-2.7011` n `8`; equity avg `3.1127` n `169`; fx avg `0.1275` n `6`; index avg `0.0324` n `27`; metal avg `-0.1133` n `21`; unknown avg `177.9013` n `1000`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1329`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1202`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1118`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1111`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.11`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1041`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.101`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal

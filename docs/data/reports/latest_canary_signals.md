# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T23:07:29.618231+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0266` n `13`; crypto_alt avg `-0.0132` n `240`; crypto_major avg `0.0695` n `8`; equity avg `0.0205` n `196`; fx avg `0.0023` n `6`; index avg `0.0014` n `27`; metal avg `0.0146` n `21`; unknown avg `-0.7485` n `1350`
- 1h: commodity avg `0.3256` n `13`; crypto_alt avg `-0.1806` n `240`; crypto_major avg `-0.3435` n `8`; equity avg `-0.1498` n `196`; fx avg `0.0099` n `6`; index avg `-0.0042` n `27`; metal avg `-0.0204` n `21`; unknown avg `39.5227` n `1352`
- 4h: commodity avg `0.1701` n `13`; crypto_alt avg `-0.0401` n `240`; crypto_major avg `-0.3147` n `8`; equity avg `0.6612` n `196`; fx avg `-0.0043` n `6`; index avg `0.1041` n `27`; metal avg `0.1476` n `21`; unknown avg `47.8192` n `1166`
- 24h: commodity avg `-0.7327` n `13`; crypto_alt avg `-1.3845` n `240`; crypto_major avg `-2.6736` n `8`; equity avg `1.1971` n `196`; fx avg `-0.0674` n `6`; index avg `0.1843` n `27`; metal avg `0.3232` n `21`; unknown avg `2.0844` n `1106`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1338`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1035`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1007`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.089`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0763`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal

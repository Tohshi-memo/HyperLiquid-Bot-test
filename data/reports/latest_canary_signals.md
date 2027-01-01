# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T07:37:27.379529+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0021` n `13`; crypto_alt avg `-0.0501` n `240`; crypto_major avg `-0.0751` n `8`; equity avg `0.0043` n `212`; fx avg `-0.001` n `6`; index avg `0.0044` n `27`; metal avg `-0.0046` n `21`; unknown avg `4.8802` n `1501`
- 1h: commodity avg `-0.0037` n `13`; crypto_alt avg `0.0793` n `240`; crypto_major avg `-0.2526` n `8`; equity avg `0.0163` n `212`; fx avg `-0.004` n `6`; index avg `0.0069` n `27`; metal avg `-0.0033` n `21`; unknown avg `5.0772` n `1479`
- 4h: commodity avg `-0.0222` n `13`; crypto_alt avg `0.3975` n `240`; crypto_major avg `0.0399` n `8`; equity avg `0.1261` n `212`; fx avg `-0.0258` n `6`; index avg `0.0287` n `27`; metal avg `0.0065` n `21`; unknown avg `4.6606` n `1435`
- 24h: commodity avg `0.3903` n `13`; crypto_alt avg `-1.6171` n `240`; crypto_major avg `-2.3035` n `8`; equity avg `-0.6358` n `212`; fx avg `-0.0013` n `6`; index avg `-0.0713` n `27`; metal avg `0.06` n `21`; unknown avg `7.5771` n `1062`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1452`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1432`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1407`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1355`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1281`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1268`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1213`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1179`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0943`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T01:52:29.379406+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0114` n `13`; crypto_alt avg `-0.1281` n `240`; crypto_major avg `0.0355` n `8`; equity avg `0.0806` n `212`; fx avg `0.0014` n `6`; index avg `0.0038` n `27`; metal avg `-0.0073` n `21`; unknown avg `0.8233` n `1505`
- 1h: commodity avg `0.0391` n `13`; crypto_alt avg `-0.1367` n `240`; crypto_major avg `-0.083` n `8`; equity avg `0.1087` n `212`; fx avg `0.0023` n `6`; index avg `0.0057` n `27`; metal avg `-0.0567` n `21`; unknown avg `0.3154` n `1477`
- 4h: commodity avg `0.0585` n `13`; crypto_alt avg `-0.0723` n `240`; crypto_major avg `-0.3573` n `8`; equity avg `0.023` n `212`; fx avg `0.0285` n `6`; index avg `-0.0039` n `27`; metal avg `-0.1061` n `21`; unknown avg `0.3785` n `1350`
- 24h: commodity avg `0.6028` n `13`; crypto_alt avg `-2.1355` n `240`; crypto_major avg `-1.9544` n `8`; equity avg `-1.2063` n `212`; fx avg `-0.0681` n `6`; index avg `-0.1297` n `27`; metal avg `1.096` n `21`; unknown avg `0.1362` n `1069`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1407`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1363`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1346`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1268`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1266`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.114`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1139`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1134`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0895`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T06:22:35.208642+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.48` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0136` n `13`; crypto_alt avg `0.1346` n `240`; crypto_major avg `0.1125` n `8`; equity avg `0.0085` n `212`; fx avg `-0.0008` n `6`; index avg `0.0008` n `27`; metal avg `0.0038` n `21`; unknown avg `0.1909` n `1505`
- 1h: commodity avg `-0.0004` n `13`; crypto_alt avg `0.0895` n `240`; crypto_major avg `0.1791` n `8`; equity avg `-0.0123` n `212`; fx avg `-0.0021` n `6`; index avg `0.0055` n `27`; metal avg `-0.0083` n `21`; unknown avg `-0.1833` n `1459`
- 4h: commodity avg `-0.0284` n `13`; crypto_alt avg `0.148` n `240`; crypto_major avg `0.1686` n `8`; equity avg `0.1869` n `212`; fx avg `0.0005` n `6`; index avg `0.0367` n `27`; metal avg `0.0328` n `21`; unknown avg `3.9068` n `1437`
- 24h: commodity avg `0.3532` n `13`; crypto_alt avg `-2.3494` n `240`; crypto_major avg `-2.5443` n `8`; equity avg `-1.1114` n `212`; fx avg `0.0042` n `6`; index avg `-0.102` n `27`; metal avg `0.0289` n `21`; unknown avg `0.9502` n `1065`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1425`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1367`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1332`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1243`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1237`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1223`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1209`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1176`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0914`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal

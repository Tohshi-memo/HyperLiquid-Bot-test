# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T13:22:28.494330+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.0` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0326` n `13`; crypto_alt avg `-0.3127` n `240`; crypto_major avg `-0.1448` n `8`; equity avg `-0.0525` n `209`; fx avg `-0.0245` n `6`; index avg `-0.0004` n `27`; metal avg `0.0172` n `21`; unknown avg `0.1188` n `1507`
- 1h: commodity avg `-0.0349` n `13`; crypto_alt avg `0.1205` n `240`; crypto_major avg `0.3657` n `8`; equity avg `-0.1238` n `209`; fx avg `-0.0491` n `6`; index avg `-0.011` n `27`; metal avg `0.0307` n `21`; unknown avg `0.1194` n `1481`
- 4h: commodity avg `-0.0596` n `13`; crypto_alt avg `0.0998` n `240`; crypto_major avg `0.7766` n `8`; equity avg `-0.2157` n `209`; fx avg `-0.0612` n `6`; index avg `-0.02` n `27`; metal avg `-0.1592` n `21`; unknown avg `2.9775` n `1467`
- 24h: commodity avg `0.6218` n `13`; crypto_alt avg `1.7191` n `240`; crypto_major avg `3.4212` n `8`; equity avg `-1.882` n `209`; fx avg `-0.0987` n `6`; index avg `-0.2427` n `27`; metal avg `1.0893` n `21`; unknown avg `16.6485` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1641`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1625`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1381`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1339`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1169`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1025`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.102`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.101`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal

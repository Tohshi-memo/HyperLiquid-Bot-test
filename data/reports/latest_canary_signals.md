# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T00:22:45.207112+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.0` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0659` n `13`; crypto_alt avg `0.0249` n `240`; crypto_major avg `0.0119` n `8`; equity avg `-0.0193` n `212`; fx avg `-0.0007` n `6`; index avg `-0.0023` n `27`; metal avg `0.0023` n `21`; unknown avg `0.5614` n `1467`
- 1h: commodity avg `-0.0521` n `13`; crypto_alt avg `0.2108` n `240`; crypto_major avg `0.2408` n `8`; equity avg `-0.0466` n `212`; fx avg `0.0123` n `6`; index avg `0.0006` n `27`; metal avg `-0.0197` n `21`; unknown avg `0.5774` n `1393`
- 4h: commodity avg `0.017` n `13`; crypto_alt avg `0.4697` n `240`; crypto_major avg `0.2784` n `8`; equity avg `-0.2394` n `212`; fx avg `0.019` n `6`; index avg `-0.0106` n `27`; metal avg `-0.0821` n `21`; unknown avg `0.2263` n `1140`
- 24h: commodity avg `0.892` n `13`; crypto_alt avg `-0.8937` n `240`; crypto_major avg `-0.4719` n `8`; equity avg `-1.134` n `212`; fx avg `-0.0737` n `6`; index avg `-0.103` n `27`; metal avg `1.3035` n `21`; unknown avg `0.2762` n `1075`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1393`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1353`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1339`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.127`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1245`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1125`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1094`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0906`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T03:07:26.639158+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.1` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0316` n `13`; crypto_alt avg `0.6644` n `240`; crypto_major avg `0.2735` n `8`; equity avg `0.1672` n `169`; fx avg `0.0147` n `6`; index avg `0.0168` n `27`; metal avg `0.0077` n `21`; unknown avg `0.9885` n `1250`
- 1h: commodity avg `0.032` n `13`; crypto_alt avg `1.1542` n `240`; crypto_major avg `0.1233` n `8`; equity avg `0.4314` n `169`; fx avg `0.0498` n `6`; index avg `0.0524` n `27`; metal avg `0.0129` n `21`; unknown avg `1.4002` n `1254`
- 4h: commodity avg `-0.0573` n `13`; crypto_alt avg `2.2144` n `240`; crypto_major avg `1.4179` n `8`; equity avg `0.5023` n `169`; fx avg `0.0559` n `6`; index avg `0.0464` n `27`; metal avg `0.1432` n `21`; unknown avg `2.2864` n `1236`
- 24h: commodity avg `-0.8334` n `13`; crypto_alt avg `-12.9521` n `240`; crypto_major avg `-14.0247` n `8`; equity avg `-3.3488` n `169`; fx avg `0.0979` n `6`; index avg `-0.3755` n `27`; metal avg `0.5941` n `21`; unknown avg `0.1262` n `1013`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.121`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1043`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1029`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1019`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0888`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal

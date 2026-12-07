# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T19:52:29.108389+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0119` n `13`; crypto_alt avg `0.0818` n `240`; crypto_major avg `0.1794` n `8`; equity avg `-0.0503` n `169`; fx avg `0.0023` n `6`; index avg `0.0022` n `27`; metal avg `0.0211` n `21`; unknown avg `0.2438` n `1270`
- 1h: commodity avg `-0.15` n `13`; crypto_alt avg `0.09` n `240`; crypto_major avg `-0.0915` n `8`; equity avg `-0.3763` n `169`; fx avg `-0.0053` n `6`; index avg `-0.0194` n `27`; metal avg `0.0465` n `21`; unknown avg `2.3151` n `1248`
- 4h: commodity avg `-0.5292` n `13`; crypto_alt avg `-0.356` n `240`; crypto_major avg `-1.0153` n `8`; equity avg `-0.4303` n `169`; fx avg `0.0016` n `6`; index avg `-0.0299` n `27`; metal avg `0.0542` n `21`; unknown avg `1.3197` n `1236`
- 24h: commodity avg `-0.8395` n `13`; crypto_alt avg `0.5202` n `240`; crypto_major avg `-1.1198` n `8`; equity avg `-4.2553` n `169`; fx avg `-0.0809` n `6`; index avg `-0.349` n `27`; metal avg `-0.4401` n `21`; unknown avg `1.3141` n `1021`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1548`, n `669`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1203`, n `669`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1094`, n `669`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1085`, n `669`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1`, n `669`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0922`, n `669`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0851`, n `669`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0837`, n `669`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.082`, n `669`, weak_sample_signal

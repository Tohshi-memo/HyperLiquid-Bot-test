# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T04:22:32.462544+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.55` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0558` n `13`; crypto_alt avg `0.0626` n `240`; crypto_major avg `0.0279` n `8`; equity avg `-0.0937` n `206`; fx avg `-0.0046` n `6`; index avg `-0.0183` n `27`; metal avg `-0.0361` n `21`; unknown avg `1.4075` n `1402`
- 1h: commodity avg `-0.0005` n `13`; crypto_alt avg `0.1831` n `240`; crypto_major avg `0.1523` n `8`; equity avg `-0.1435` n `206`; fx avg `-0.027` n `6`; index avg `-0.0336` n `27`; metal avg `0.067` n `21`; unknown avg `1.4339` n `1360`
- 4h: commodity avg `0.2277` n `13`; crypto_alt avg `1.0074` n `240`; crypto_major avg `0.3878` n `8`; equity avg `0.1673` n `206`; fx avg `-0.0545` n `6`; index avg `-0.0042` n `27`; metal avg `0.2118` n `21`; unknown avg `0.2424` n `1356`
- 24h: commodity avg `-0.339` n `13`; crypto_alt avg `1.3621` n `240`; crypto_major avg `1.0519` n `8`; equity avg `0.4845` n `206`; fx avg `0.0052` n `6`; index avg `0.0907` n `27`; metal avg `0.2951` n `21`; unknown avg `3.4765` n `940`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1201`, n `669`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1188`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1127`, n `669`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1094`, n `669`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.101`, n `669`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1006`, n `669`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1006`, n `669`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0915`, n `669`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0913`, n `669`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0842`, n `669`, weak_sample_signal

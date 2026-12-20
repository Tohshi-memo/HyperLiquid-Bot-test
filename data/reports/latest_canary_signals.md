# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T19:22:39.267597+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0005` n `13`; crypto_alt avg `-0.0692` n `240`; crypto_major avg `-0.0243` n `8`; equity avg `0.1039` n `170`; fx avg `-0.0016` n `6`; index avg `0.0116` n `27`; metal avg `0.006` n `21`; unknown avg `0.1718` n `1285`
- 1h: commodity avg `-0.0091` n `13`; crypto_alt avg `0.3721` n `240`; crypto_major avg `0.4182` n `8`; equity avg `0.16` n `170`; fx avg `0.0036` n `6`; index avg `0.0122` n `27`; metal avg `0.0086` n `21`; unknown avg `0.0863` n `1265`
- 4h: commodity avg `-0.0064` n `13`; crypto_alt avg `0.3632` n `240`; crypto_major avg `1.0567` n `8`; equity avg `0.3642` n `170`; fx avg `0.0053` n `6`; index avg `0.0317` n `27`; metal avg `0.0258` n `21`; unknown avg `0.332` n `1227`
- 24h: commodity avg `0.0316` n `13`; crypto_alt avg `-0.6662` n `240`; crypto_major avg `0.0794` n `8`; equity avg `-0.2239` n `170`; fx avg `0.001` n `6`; index avg `-0.0021` n `27`; metal avg `-0.0052` n `21`; unknown avg `-0.3245` n `1002`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0821`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0741`, n `669`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0704`, n `669`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0703`, n `669`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0669`, n `669`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.059`, n `669`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0561`, n `669`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0558`, n `669`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0549`, n `669`, weak_sample_signal
- news_risk_score -> unknown_forward_1h_return_pct: corr `0.0497`, n `669`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T09:52:30.738937+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0055` n `13`; crypto_alt avg `0.0678` n `240`; crypto_major avg `0.0056` n `8`; equity avg `0.002` n `206`; fx avg `0.0` n `6`; index avg `0.0035` n `27`; metal avg `0.0054` n `21`; unknown avg `-0.1588` n `1371`
- 1h: commodity avg `-0.0223` n `13`; crypto_alt avg `0.0562` n `240`; crypto_major avg `-0.2501` n `8`; equity avg `-0.0247` n `206`; fx avg `0.0026` n `6`; index avg `0.0013` n `27`; metal avg `0.0034` n `21`; unknown avg `1.27` n `1351`
- 4h: commodity avg `-0.0119` n `13`; crypto_alt avg `0.7175` n `240`; crypto_major avg `0.5727` n `8`; equity avg `0.1084` n `206`; fx avg `0.0037` n `6`; index avg `0.0141` n `27`; metal avg `0.016` n `21`; unknown avg `2.3939` n `1283`
- 24h: commodity avg `-0.0494` n `13`; crypto_alt avg `0.4194` n `240`; crypto_major avg `0.8005` n `8`; equity avg `0.4843` n `203`; fx avg `-0.0089` n `6`; index avg `0.0084` n `27`; metal avg `0.0566` n `21`; unknown avg `155.0821` n `1051`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0938`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0787`, n `668`, weak_sample_signal

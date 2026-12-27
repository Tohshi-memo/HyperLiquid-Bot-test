# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T10:22:25.554562+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0069` n `13`; crypto_alt avg `0.0466` n `240`; crypto_major avg `0.1535` n `8`; equity avg `0.0433` n `206`; fx avg `0.0036` n `6`; index avg `0.003` n `27`; metal avg `0.0022` n `21`; unknown avg `-0.0114` n `1375`
- 1h: commodity avg `0.005` n `13`; crypto_alt avg `-0.1444` n `240`; crypto_major avg `-0.228` n `8`; equity avg `0.0787` n `206`; fx avg `0.003` n `6`; index avg `0.0081` n `27`; metal avg `0.0052` n `21`; unknown avg `2.3076` n `1353`
- 4h: commodity avg `-0.0053` n `13`; crypto_alt avg `0.5102` n `240`; crypto_major avg `0.5698` n `8`; equity avg `0.1547` n `206`; fx avg `0.0058` n `6`; index avg `0.0134` n `27`; metal avg `0.0156` n `21`; unknown avg `4.1612` n `1301`
- 24h: commodity avg `-0.0527` n `13`; crypto_alt avg `0.4515` n `240`; crypto_major avg `0.6916` n `8`; equity avg `0.5597` n `203`; fx avg `-0.0124` n `6`; index avg `0.0119` n `27`; metal avg `0.0561` n `21`; unknown avg `154.7791` n `1053`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0928`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0903`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0842`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal

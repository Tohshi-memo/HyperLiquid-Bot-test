# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T19:52:25.776498+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0337` n `13`; crypto_alt avg `0.1854` n `240`; crypto_major avg `0.0468` n `8`; equity avg `0.0028` n `169`; fx avg `0.0005` n `6`; index avg `-0.0014` n `27`; metal avg `-0.0085` n `21`; unknown avg `3.9411` n `1276`
- 1h: commodity avg `-0.0255` n `13`; crypto_alt avg `0.2342` n `240`; crypto_major avg `0.1787` n `8`; equity avg `-0.0265` n `169`; fx avg `0.0057` n `6`; index avg `-0.0057` n `27`; metal avg `-0.0054` n `21`; unknown avg `0.5983` n `1256`
- 4h: commodity avg `-0.0147` n `13`; crypto_alt avg `0.0573` n `240`; crypto_major avg `-0.7213` n `8`; equity avg `-0.0699` n `169`; fx avg `0.0062` n `6`; index avg `-0.0124` n `27`; metal avg `0.0027` n `21`; unknown avg `0.471` n `1214`
- 24h: commodity avg `-0.1776` n `13`; crypto_alt avg `0.0626` n `240`; crypto_major avg `1.4426` n `8`; equity avg `0.4823` n `169`; fx avg `-0.0131` n `6`; index avg `-0.0155` n `27`; metal avg `0.1065` n `21`; unknown avg `0.9394` n `1069`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1617`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1354`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1167`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1131`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0962`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0898`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0841`, n `668`, weak_sample_signal

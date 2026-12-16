# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T13:07:40.800310+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1626` n `13`; crypto_alt avg `0.0387` n `240`; crypto_major avg `-0.1348` n `8`; equity avg `0.1601` n `169`; fx avg `-0.01` n `6`; index avg `0.0013` n `27`; metal avg `-0.1458` n `21`; unknown avg `0.0541` n `1265`
- 1h: commodity avg `0.1831` n `13`; crypto_alt avg `0.3689` n `240`; crypto_major avg `-0.1461` n `8`; equity avg `0.5904` n `169`; fx avg `-0.0064` n `6`; index avg `0.0532` n `27`; metal avg `-0.069` n `21`; unknown avg `-0.1521` n `1267`
- 4h: commodity avg `0.3918` n `13`; crypto_alt avg `-0.03` n `240`; crypto_major avg `-0.4104` n `8`; equity avg `0.651` n `169`; fx avg `-0.0922` n `6`; index avg `0.0549` n `27`; metal avg `-0.063` n `21`; unknown avg `-0.242` n `1250`
- 24h: commodity avg `0.3563` n `13`; crypto_alt avg `-0.6417` n `240`; crypto_major avg `-1.8757` n `8`; equity avg `0.7683` n `169`; fx avg `-0.012` n `6`; index avg `-0.0535` n `27`; metal avg `-0.44` n `21`; unknown avg `43.507` n `1150`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1563`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1544`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1376`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1335`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.11`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0538`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0517`, n `668`, weak_sample_signal

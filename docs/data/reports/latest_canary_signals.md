# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T01:07:29.337171+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.84` - Polymarket crypto volume is unusually high.
- 1h_index_leads_crypto: score `1.1069` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0378` n `13`; crypto_alt avg `-0.1954` n `240`; crypto_major avg `-0.2356` n `8`; equity avg `-0.1325` n `188`; fx avg `-0.0348` n `6`; index avg `-0.0254` n `27`; metal avg `-0.0442` n `21`; unknown avg `0.0625` n `1352`
- 1h: commodity avg `-0.0747` n `13`; crypto_alt avg `-0.8501` n `240`; crypto_major avg `-1.1297` n `8`; equity avg `-0.2766` n `188`; fx avg `-0.051` n `6`; index avg `-0.0228` n `27`; metal avg `-0.0509` n `21`; unknown avg `0.466` n `1352`
- 4h: commodity avg `-0.1519` n `13`; crypto_alt avg `-0.1046` n `240`; crypto_major avg `-0.6297` n `8`; equity avg `0.2815` n `188`; fx avg `-0.0464` n `6`; index avg `0.071` n `27`; metal avg `0.0555` n `21`; unknown avg `20.1717` n `1320`
- 24h: commodity avg `0.5659` n `13`; crypto_alt avg `2.0213` n `240`; crypto_major avg `3.4662` n `8`; equity avg `-1.6185` n `188`; fx avg `0.0058` n `6`; index avg `-0.0603` n `27`; metal avg `-0.0864` n `21`; unknown avg `5.3692` n `1022`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1744`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1353`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.097`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0891`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0565`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0523`, n `668`, weak_sample_signal

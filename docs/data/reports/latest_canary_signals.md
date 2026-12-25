# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T23:37:36.609885+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0024` n `13`; crypto_alt avg `0.1288` n `240`; crypto_major avg `0.0156` n `8`; equity avg `0.0143` n `198`; fx avg `-0.0016` n `6`; index avg `0.0008` n `27`; metal avg `0.0105` n `21`; unknown avg `-0.1681` n `1374`
- 1h: commodity avg `-0.0815` n `13`; crypto_alt avg `0.2717` n `240`; crypto_major avg `-0.0826` n `8`; equity avg `0.0328` n `198`; fx avg `0.0197` n `6`; index avg `0.0048` n `27`; metal avg `0.0104` n `21`; unknown avg `6.5684` n `1320`
- 4h: commodity avg `-0.0115` n `13`; crypto_alt avg `0.6554` n `240`; crypto_major avg `0.6271` n `8`; equity avg `0.107` n `198`; fx avg `0.0299` n `6`; index avg `0.0141` n `27`; metal avg `0.0187` n `21`; unknown avg `21.7054` n `1158`
- 24h: commodity avg `0.0566` n `13`; crypto_alt avg `0.02` n `240`; crypto_major avg `0.5994` n `8`; equity avg `-0.3609` n `198`; fx avg `-0.0101` n `6`; index avg `-0.0482` n `27`; metal avg `0.0813` n `21`; unknown avg `23.7367` n `1090`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1146`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0774`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0765`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal

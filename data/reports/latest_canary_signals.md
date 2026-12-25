# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T20:22:44.062560+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0209` n `13`; crypto_alt avg `-0.1185` n `240`; crypto_major avg `-0.1126` n `8`; equity avg `0.0097` n `198`; fx avg `-0.0013` n `6`; index avg `0.004` n `27`; metal avg `0.0005` n `21`; unknown avg `16.2252` n `1376`
- 1h: commodity avg `0.0164` n `13`; crypto_alt avg `-0.0281` n `240`; crypto_major avg `-0.0664` n `8`; equity avg `-0.0114` n `198`; fx avg `-0.0046` n `6`; index avg `0.0018` n `27`; metal avg `0.0021` n `21`; unknown avg `22.1638` n `1346`
- 4h: commodity avg `-0.0463` n `13`; crypto_alt avg `0.049` n `240`; crypto_major avg `-0.0115` n `8`; equity avg `-0.0004` n `198`; fx avg `-0.013` n `6`; index avg `0.0082` n `27`; metal avg `-0.0035` n `21`; unknown avg `20.5491` n `1342`
- 24h: commodity avg `0.1043` n `13`; crypto_alt avg `0.6874` n `240`; crypto_major avg `1.4452` n `8`; equity avg `-0.0835` n `198`; fx avg `-0.0467` n `6`; index avg `-0.0387` n `27`; metal avg `0.1092` n `21`; unknown avg `38.8029` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0856`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0774`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0702`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T20:37:36.183411+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0274` n `13`; crypto_alt avg `-0.0074` n `240`; crypto_major avg `0.0073` n `8`; equity avg `-0.0008` n `198`; fx avg `0.0` n `6`; index avg `-0.0004` n `27`; metal avg `-0.0012` n `21`; unknown avg `8.8652` n `1372`
- 1h: commodity avg `0.0482` n `13`; crypto_alt avg `-0.0456` n `240`; crypto_major avg `-0.1454` n `8`; equity avg `-0.0027` n `198`; fx avg `-0.0046` n `6`; index avg `0.0014` n `27`; metal avg `0.0027` n `21`; unknown avg `30.7563` n `1342`
- 4h: commodity avg `-0.0102` n `13`; crypto_alt avg `0.0493` n `240`; crypto_major avg `-0.0487` n `8`; equity avg `0.0061` n `198`; fx avg `-0.012` n `6`; index avg `0.0086` n `27`; metal avg `-0.0165` n `21`; unknown avg `26.4145` n `1342`
- 24h: commodity avg `0.1193` n `13`; crypto_alt avg `0.7054` n `240`; crypto_major avg `1.4579` n `8`; equity avg `-0.0981` n `198`; fx avg `-0.0375` n `6`; index avg `-0.0378` n `27`; metal avg `0.112` n `21`; unknown avg `48.3621` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1132`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0847`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0833`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0774`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0708`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.069`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T19:37:33.298831+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0043` n `13`; crypto_alt avg `0.0106` n `240`; crypto_major avg `0.0866` n `8`; equity avg `-0.0095` n `198`; fx avg `0.0` n `6`; index avg `0.0` n `27`; metal avg `-0.0018` n `21`; unknown avg `0.46` n `1374`
- 1h: commodity avg `0.0395` n `13`; crypto_alt avg `0.034` n `240`; crypto_major avg `-0.0398` n `8`; equity avg `-0.029` n `198`; fx avg `-0.0027` n `6`; index avg `-0.0016` n `27`; metal avg `-0.0104` n `21`; unknown avg `1.6982` n `1356`
- 4h: commodity avg `0.0` n `5`; crypto_alt avg `0.1856` n `240`; crypto_major avg `0.2736` n `8`; equity avg `0.0919` n `70`; fx avg `0.0` n `1`; index avg `0.0` n `20`; metal avg `0.0042` n `15`; unknown avg `6.0636` n `1333`
- 24h: commodity avg `0.0485` n `13`; crypto_alt avg `0.5505` n `240`; crypto_major avg `1.4644` n `8`; equity avg `-0.1021` n `198`; fx avg `-0.0357` n `6`; index avg `-0.0467` n `27`; metal avg `0.0877` n `21`; unknown avg `3.5932` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1083`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0883`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0864`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0778`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0767`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0708`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal

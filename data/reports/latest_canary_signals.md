# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T01:22:27.773503+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0002` n `13`; crypto_alt avg `-0.05` n `240`; crypto_major avg `0.0978` n `8`; equity avg `-0.0141` n `198`; fx avg `0.0014` n `6`; index avg `0.0025` n `27`; metal avg `-0.0027` n `21`; unknown avg `0.7563` n `1366`
- 1h: commodity avg `-0.0128` n `13`; crypto_alt avg `-0.2051` n `240`; crypto_major avg `0.2039` n `8`; equity avg `0.0192` n `198`; fx avg `-0.0181` n `6`; index avg `0.0022` n `27`; metal avg `-0.0084` n `21`; unknown avg `0.299` n `1350`
- 4h: commodity avg `-0.0053` n `13`; crypto_alt avg `0.8824` n `240`; crypto_major avg `1.4999` n `8`; equity avg `0.3104` n `198`; fx avg `-0.0031` n `6`; index avg `0.0099` n `27`; metal avg `0.0151` n `21`; unknown avg `3.0786` n `1320`
- 24h: commodity avg `-0.5328` n `13`; crypto_alt avg `2.0707` n `240`; crypto_major avg `2.7135` n `8`; equity avg `0.8418` n `197`; fx avg `0.0675` n `6`; index avg `0.0219` n `27`; metal avg `0.3918` n `21`; unknown avg `1.0166` n `1091`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1332`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1233`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1109`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.101`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0622`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.058`, n `668`, weak_sample_signal

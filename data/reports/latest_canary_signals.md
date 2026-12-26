# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T08:22:30.903095+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0056` n `13`; crypto_alt avg `0.0393` n `240`; crypto_major avg `0.0165` n `8`; equity avg `0.0177` n `198`; fx avg `-0.0016` n `6`; index avg `0.0014` n `27`; metal avg `0.0019` n `21`; unknown avg `-0.0591` n `1374`
- 1h: commodity avg `-0.0053` n `13`; crypto_alt avg `-0.2445` n `240`; crypto_major avg `0.0977` n `8`; equity avg `0.0393` n `198`; fx avg `0.0051` n `6`; index avg `-0.0003` n `27`; metal avg `0.0063` n `21`; unknown avg `0.2454` n `1280`
- 4h: commodity avg `0.0192` n `13`; crypto_alt avg `0.1434` n `240`; crypto_major avg `0.715` n `8`; equity avg `0.1342` n `198`; fx avg `-0.0052` n `6`; index avg `0.0019` n `27`; metal avg `0.0125` n `21`; unknown avg `-0.6522` n `1262`
- 24h: commodity avg `0.0622` n `13`; crypto_alt avg `-1.0755` n `240`; crypto_major avg `-1.3253` n `8`; equity avg `-0.1679` n `198`; fx avg `-0.0012` n `6`; index avg `-0.0213` n `27`; metal avg `0.0283` n `21`; unknown avg `7.7617` n `1032`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1191`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal

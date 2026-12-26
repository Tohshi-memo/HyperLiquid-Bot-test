# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T13:37:32.424595+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.004` n `13`; crypto_alt avg `0.0107` n `240`; crypto_major avg `-0.0185` n `8`; equity avg `-0.0092` n `198`; fx avg `0.0152` n `6`; index avg `-0.0035` n `27`; metal avg `-0.0047` n `21`; unknown avg `2.4063` n `1376`
- 1h: commodity avg `-0.0017` n `13`; crypto_alt avg `0.3749` n `240`; crypto_major avg `0.3985` n `8`; equity avg `0.0448` n `198`; fx avg `0.015` n `6`; index avg `0.0009` n `27`; metal avg `0.0073` n `21`; unknown avg `0.1347` n `1354`
- 4h: commodity avg `-0.0053` n `13`; crypto_alt avg `0.1109` n `240`; crypto_major avg `0.3654` n `8`; equity avg `0.0471` n `198`; fx avg `0.0135` n `6`; index avg `0.001` n `27`; metal avg `0.0091` n `21`; unknown avg `12.1366` n `1342`
- 24h: commodity avg `-0.1589` n `13`; crypto_alt avg `-0.4435` n `240`; crypto_major avg `-0.6664` n `8`; equity avg `-0.0794` n `198`; fx avg `0.0447` n `6`; index avg `-0.011` n `27`; metal avg `0.0326` n `21`; unknown avg `9.6839` n `1044`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1175`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0748`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.071`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0702`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T11:37:32.474920+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0718` n `13`; crypto_alt avg `0.114` n `240`; crypto_major avg `0.23` n `8`; equity avg `0.0842` n `198`; fx avg `-0.0045` n `6`; index avg `0.011` n `27`; metal avg `-0.0022` n `21`; unknown avg `1.4299` n `1368`
- 1h: commodity avg `-0.029` n `13`; crypto_alt avg `-0.0221` n `240`; crypto_major avg `-0.0813` n `8`; equity avg `0.1581` n `198`; fx avg `-0.0001` n `6`; index avg `0.0226` n `27`; metal avg `-0.0118` n `21`; unknown avg `0.8917` n `1352`
- 4h: commodity avg `-0.0499` n `13`; crypto_alt avg `0.6753` n `240`; crypto_major avg `0.5007` n `8`; equity avg `0.3849` n `198`; fx avg `-0.0079` n `6`; index avg `0.0161` n `27`; metal avg `-0.0541` n `21`; unknown avg `269.9906` n `1308`
- 24h: commodity avg `-0.2778` n `13`; crypto_alt avg `2.2011` n `240`; crypto_major avg `2.4787` n `8`; equity avg `2.1096` n `197`; fx avg `0.0027` n `6`; index avg `0.1232` n `27`; metal avg `0.5914` n `21`; unknown avg `24.5073` n `1075`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1243`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1221`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1046`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1002`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0847`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0765`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0752`, n `668`, weak_sample_signal

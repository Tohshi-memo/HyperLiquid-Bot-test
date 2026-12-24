# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T14:37:32.229664+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0469` n `13`; crypto_alt avg `0.0432` n `240`; crypto_major avg `-0.0201` n `8`; equity avg `0.2886` n `198`; fx avg `0.0172` n `6`; index avg `0.0221` n `27`; metal avg `0.0013` n `21`; unknown avg `1.6672` n `1366`
- 1h: commodity avg `-0.1003` n `13`; crypto_alt avg `0.1746` n `240`; crypto_major avg `-0.2472` n `8`; equity avg `0.3277` n `198`; fx avg `0.0199` n `6`; index avg `0.027` n `27`; metal avg `-0.0451` n `21`; unknown avg `1.2189` n `1344`
- 4h: commodity avg `-0.2473` n `13`; crypto_alt avg `0.367` n `240`; crypto_major avg `-0.0117` n `8`; equity avg `0.3485` n `198`; fx avg `0.044` n `6`; index avg `0.0543` n `27`; metal avg `-0.0736` n `21`; unknown avg `2.4872` n `1332`
- 24h: commodity avg `-0.3456` n `13`; crypto_alt avg `3.3237` n `240`; crypto_major avg `3.8226` n `8`; equity avg `2.9122` n `197`; fx avg `0.0474` n `6`; index avg `0.2145` n `27`; metal avg `0.6813` n `21`; unknown avg `30.1021` n `1071`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1296`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1293`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1063`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1031`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0974`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0775`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0773`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0755`, n `668`, weak_sample_signal

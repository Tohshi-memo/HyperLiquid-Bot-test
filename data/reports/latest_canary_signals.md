# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T02:52:29.912477+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0305` n `13`; crypto_alt avg `0.0871` n `240`; crypto_major avg `0.0511` n `8`; equity avg `0.2838` n `196`; fx avg `-0.0107` n `6`; index avg `0.0329` n `27`; metal avg `0.1129` n `21`; unknown avg `1.4715` n `1363`
- 1h: commodity avg `-0.0618` n `13`; crypto_alt avg `0.0472` n `240`; crypto_major avg `0.1397` n `8`; equity avg `0.083` n `196`; fx avg `-0.0056` n `6`; index avg `-0.0008` n `27`; metal avg `0.1311` n `21`; unknown avg `0.247` n `1350`
- 4h: commodity avg `-0.1353` n `13`; crypto_alt avg `0.2359` n `240`; crypto_major avg `0.5621` n `8`; equity avg `-0.1043` n `196`; fx avg `0.0072` n `6`; index avg `-0.0482` n `27`; metal avg `0.1461` n `21`; unknown avg `-0.4692` n `1332`
- 24h: commodity avg `-0.7516` n `13`; crypto_alt avg `1.3785` n `240`; crypto_major avg `0.8922` n `8`; equity avg `1.9725` n `196`; fx avg `-0.0481` n `6`; index avg `0.1802` n `27`; metal avg `0.4489` n `21`; unknown avg `3.6396` n `1102`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1331`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1065`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0997`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0881`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T20:22:34.405213+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0033` n `13`; crypto_alt avg `-0.0719` n `240`; crypto_major avg `0.0972` n `8`; equity avg `0.0221` n `170`; fx avg `-0.0007` n `6`; index avg `0.0012` n `27`; metal avg `0.0023` n `21`; unknown avg `0.4179` n `1290`
- 1h: commodity avg `-0.0079` n `13`; crypto_alt avg `-0.4383` n `240`; crypto_major avg `-0.2112` n `8`; equity avg `-0.0006` n `170`; fx avg `-0.0008` n `6`; index avg `0.0037` n `27`; metal avg `-0.006` n `21`; unknown avg `0.5345` n `1256`
- 4h: commodity avg `-0.007` n `13`; crypto_alt avg `-1.0248` n `240`; crypto_major avg `-0.5704` n `8`; equity avg `-0.1077` n `170`; fx avg `-0.0007` n `6`; index avg `-0.0106` n `27`; metal avg `-0.0161` n `21`; unknown avg `0.2535` n `1222`
- 24h: commodity avg `-0.102` n `13`; crypto_alt avg `1.3276` n `240`; crypto_major avg `2.5982` n `8`; equity avg `0.8269` n `170`; fx avg `0.0434` n `6`; index avg `0.0105` n `27`; metal avg `0.0576` n `21`; unknown avg `29.442` n `907`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1166`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0873`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0643`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0616`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal

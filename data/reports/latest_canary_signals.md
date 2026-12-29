# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T11:07:43.709237+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1973` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0628` n `13`; crypto_alt avg `-0.1584` n `240`; crypto_major avg `-0.1187` n `8`; equity avg `-0.0675` n `206`; fx avg `0.0094` n `6`; index avg `-0.0123` n `27`; metal avg `-0.0949` n `21`; unknown avg `0.5296` n `1383`
- 1h: commodity avg `-0.1567` n `13`; crypto_alt avg `-0.5756` n `240`; crypto_major avg `-0.6975` n `8`; equity avg `-0.1059` n `206`; fx avg `0.0392` n `6`; index avg `-0.0034` n `27`; metal avg `-0.2773` n `21`; unknown avg `3.3489` n `1383`
- 4h: commodity avg `-0.0762` n `13`; crypto_alt avg `-0.6358` n `240`; crypto_major avg `-1.2483` n `8`; equity avg `-0.4467` n `206`; fx avg `0.05` n `6`; index avg `-0.051` n `27`; metal avg `-0.0973` n `21`; unknown avg `8.9996` n `1328`
- 24h: commodity avg `-0.4176` n `13`; crypto_alt avg `1.1336` n `240`; crypto_major avg `-0.0622` n `8`; equity avg `1.164` n `206`; fx avg `-0.0813` n `6`; index avg `0.1184` n `27`; metal avg `0.3109` n `21`; unknown avg `7.3425` n `1040`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1316`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1226`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1049`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0948`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0767`, n `668`, weak_sample_signal

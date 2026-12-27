# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T10:07:34.505851+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0035` n `13`; crypto_alt avg `-0.1053` n `240`; crypto_major avg `-0.1618` n `8`; equity avg `0.0259` n `206`; fx avg `-0.002` n `6`; index avg `0.0015` n `27`; metal avg `-0.0014` n `21`; unknown avg `2.7728` n `1353`
- 1h: commodity avg `-0.0271` n `13`; crypto_alt avg `0.0104` n `240`; crypto_major avg `-0.2019` n `8`; equity avg `0.0365` n `206`; fx avg `0.0026` n `6`; index avg `0.006` n `27`; metal avg `0.0051` n `21`; unknown avg `2.6146` n `1349`
- 4h: commodity avg `-0.0161` n `13`; crypto_alt avg `0.6018` n `240`; crypto_major avg `0.3809` n `8`; equity avg `0.1051` n `206`; fx avg `0.003` n `6`; index avg `0.0105` n `27`; metal avg `0.0123` n `21`; unknown avg `4.4643` n `1301`
- 24h: commodity avg `-0.0521` n `13`; crypto_alt avg `0.4674` n `240`; crypto_major avg `0.7851` n `8`; equity avg `0.5377` n `203`; fx avg `-0.0112` n `6`; index avg `0.0115` n `27`; metal avg `0.0565` n `21`; unknown avg `154.8426` n `1053`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1161`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0937`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T15:17:38.818575+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0682` n `13`; crypto_alt avg `-0.0197` n `240`; crypto_major avg `0.163` n `8`; equity avg `-0.0395` n `170`; fx avg `0.0165` n `6`; index avg `0.0003` n `27`; metal avg `0.011` n `21`; unknown avg `-0.0463` n `1281`
- 1h: commodity avg `0.0747` n `13`; crypto_alt avg `0.7615` n `240`; crypto_major avg `1.3879` n `8`; equity avg `0.5257` n `170`; fx avg `-0.0284` n `6`; index avg `-0.0094` n `27`; metal avg `-0.0011` n `21`; unknown avg `1.8272` n `1261`
- 4h: commodity avg `0.3315` n `13`; crypto_alt avg `0.4452` n `240`; crypto_major avg `0.6611` n `8`; equity avg `0.6211` n `170`; fx avg `-0.0762` n `6`; index avg `0.0243` n `27`; metal avg `-0.0126` n `21`; unknown avg `-0.193` n `1249`
- 24h: commodity avg `0.3018` n `13`; crypto_alt avg `-0.0541` n `240`; crypto_major avg `-0.9546` n `8`; equity avg `0.4626` n `170`; fx avg `0.0399` n `6`; index avg `0.0602` n `27`; metal avg `-0.2273` n `21`; unknown avg `280.2442` n `1110`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1423`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1252`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1019`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0762`, n `668`, weak_sample_signal

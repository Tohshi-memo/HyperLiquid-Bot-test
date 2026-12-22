# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T14:38:00.456002+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.128` n `13`; crypto_alt avg `0.0457` n `240`; crypto_major avg `0.1305` n `8`; equity avg `0.0428` n `188`; fx avg `0.0013` n `6`; index avg `0.0098` n `27`; metal avg `0.1056` n `21`; unknown avg `0.8065` n `1368`
- 1h: commodity avg `-0.1173` n `13`; crypto_alt avg `0.1892` n `240`; crypto_major avg `0.4735` n `8`; equity avg `0.3652` n `188`; fx avg `-0.0026` n `6`; index avg `0.0454` n `27`; metal avg `0.1146` n `21`; unknown avg `0.968` n `1346`
- 4h: commodity avg `0.242` n `13`; crypto_alt avg `-0.6446` n `240`; crypto_major avg `-0.5621` n `8`; equity avg `-0.2166` n `188`; fx avg `0.0276` n `6`; index avg `-0.0042` n `27`; metal avg `0.0556` n `21`; unknown avg `0.4008` n `1226`
- 24h: commodity avg `0.7743` n `13`; crypto_alt avg `-0.9841` n `240`; crypto_major avg `0.0238` n `8`; equity avg `-2.2301` n `187`; fx avg `0.062` n `6`; index avg `-0.2188` n `27`; metal avg `-0.3087` n `21`; unknown avg `0.1278` n `992`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1066`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.104`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0727`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0723`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0686`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0656`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0635`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0586`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0578`, n `668`, weak_sample_signal

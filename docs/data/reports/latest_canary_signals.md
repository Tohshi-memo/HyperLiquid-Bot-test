# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T21:37:31.399897+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0221` n `13`; crypto_alt avg `-0.3121` n `240`; crypto_major avg `-0.2304` n `8`; equity avg `-0.0343` n `188`; fx avg `-0.0001` n `6`; index avg `-0.0056` n `27`; metal avg `-0.0304` n `21`; unknown avg `0.2251` n `1284`
- 1h: commodity avg `0.0261` n `13`; crypto_alt avg `0.3444` n `240`; crypto_major avg `0.4226` n `8`; equity avg `0.2265` n `188`; fx avg `0.0016` n `6`; index avg `0.0284` n `27`; metal avg `0.0058` n `21`; unknown avg `268.3818` n `1124`
- 4h: commodity avg `0.1571` n `13`; crypto_alt avg `0.2079` n `240`; crypto_major avg `-0.5132` n `8`; equity avg `0.1213` n `188`; fx avg `-0.002` n `6`; index avg `0.0607` n `27`; metal avg `-0.0158` n `21`; unknown avg `0.4654` n `1096`
- 24h: commodity avg `0.3392` n `13`; crypto_alt avg `-2.671` n `240`; crypto_major avg `-2.7138` n `8`; equity avg `0.2975` n `187`; fx avg `-0.1183` n `6`; index avg `0.0488` n `27`; metal avg `-0.2313` n `21`; unknown avg `0.1482` n `838`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1255`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0738`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0719`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0715`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal

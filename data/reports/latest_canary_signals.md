# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T19:46:43.694212+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.11` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0208` n `13`; crypto_alt avg `-0.0722` n `240`; crypto_major avg `0.0172` n `8`; equity avg `0.0481` n `212`; fx avg `-0.0029` n `6`; index avg `0.0039` n `27`; metal avg `-0.0156` n `21`; unknown avg `0.9053` n `1504`
- 1h: commodity avg `0.0765` n `13`; crypto_alt avg `0.1049` n `240`; crypto_major avg `0.3752` n `8`; equity avg `0.1362` n `212`; fx avg `-0.002` n `6`; index avg `-0.0012` n `27`; metal avg `-0.029` n `21`; unknown avg `4.937` n `1476`
- 4h: commodity avg `-0.0582` n `13`; crypto_alt avg `-0.6291` n `240`; crypto_major avg `-0.8667` n `8`; equity avg `-0.3653` n `212`; fx avg `-0.0363` n `6`; index avg `-0.0811` n `27`; metal avg `-0.1658` n `21`; unknown avg `1.6075` n `1456`
- 24h: commodity avg `1.232` n `13`; crypto_alt avg `0.5917` n `240`; crypto_major avg `1.9609` n `8`; equity avg `-0.968` n `212`; fx avg `-0.1372` n `6`; index avg `-0.1426` n `27`; metal avg `1.3493` n `21`; unknown avg `3.7748` n `1077`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1499`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1433`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1384`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.137`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1207`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1156`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.112`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1103`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.109`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.101`, n `668`, weak_sample_signal

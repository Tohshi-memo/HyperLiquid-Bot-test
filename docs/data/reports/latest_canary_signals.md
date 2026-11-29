# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T06:07:28.343865+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `73.45` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0002` n `13`; crypto_alt avg `0.0323` n `239`; crypto_major avg `0.0482` n `8`; equity avg `0.1744` n `168`; fx avg `-0.0053` n `6`; index avg `0.021` n `27`; metal avg `0.0016` n `20`; unknown avg `8.0635` n `1224`
- 1h: commodity avg `0.006` n `13`; crypto_alt avg `-0.0546` n `239`; crypto_major avg `0.5049` n `8`; equity avg `0.288` n `168`; fx avg `-0.0055` n `6`; index avg `0.0316` n `27`; metal avg `0.0066` n `20`; unknown avg `3.0859` n `1230`
- 4h: commodity avg `-0.0017` n `13`; crypto_alt avg `-0.3075` n `239`; crypto_major avg `0.277` n `8`; equity avg `0.5157` n `168`; fx avg `-0.007` n `6`; index avg `0.0565` n `27`; metal avg `0.0117` n `20`; unknown avg `8.067` n `1214`
- 24h: commodity avg `0.1009` n `13`; crypto_alt avg `-1.5078` n `239`; crypto_major avg `-0.2393` n `8`; equity avg `0.8627` n `168`; fx avg `-0.0132` n `6`; index avg `0.0847` n `27`; metal avg `0.0885` n `20`; unknown avg `0.6822` n `1055`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1669`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.149`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1387`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1347`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0713`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0596`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0584`, n `668`, weak_sample_signal

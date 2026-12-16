# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T03:22:37.803793+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0052` n `13`; crypto_alt avg `0.1707` n `240`; crypto_major avg `0.2281` n `8`; equity avg `0.2695` n `169`; fx avg `0.0044` n `6`; index avg `0.0166` n `27`; metal avg `0.0067` n `21`; unknown avg `-0.1921` n `1278`
- 1h: commodity avg `0.0612` n `13`; crypto_alt avg `0.707` n `240`; crypto_major avg `0.7071` n `8`; equity avg `1.4212` n `169`; fx avg `-0.0427` n `6`; index avg `0.1594` n `27`; metal avg `0.2282` n `21`; unknown avg `0.5748` n `1264`
- 4h: commodity avg `0.1979` n `13`; crypto_alt avg `1.4862` n `240`; crypto_major avg `0.8267` n `8`; equity avg `1.0761` n `169`; fx avg `0.0991` n `6`; index avg `0.1842` n `27`; metal avg `0.0031` n `21`; unknown avg `3.0635` n `1238`
- 24h: commodity avg `0.0536` n `13`; crypto_alt avg `1.381` n `240`; crypto_major avg `0.3303` n `8`; equity avg `0.0896` n `169`; fx avg `0.2034` n `6`; index avg `-0.033` n `27`; metal avg `0.0273` n `21`; unknown avg `45.1419` n `1125`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1594`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1593`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1575`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1541`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1245`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1181`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1062`, n `668`, weak_sample_signal

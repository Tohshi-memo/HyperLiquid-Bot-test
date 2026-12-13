# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T06:37:32.614002+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0087` n `13`; crypto_alt avg `0.2531` n `240`; crypto_major avg `0.0383` n `8`; equity avg `0.0538` n `169`; fx avg `-0.0037` n `6`; index avg `0.0012` n `27`; metal avg `-0.0016` n `21`; unknown avg `0.0149` n `1274`
- 1h: commodity avg `0.029` n `13`; crypto_alt avg `0.1803` n `240`; crypto_major avg `0.2402` n `8`; equity avg `0.0636` n `169`; fx avg `-0.0055` n `6`; index avg `0.0121` n `27`; metal avg `-0.0064` n `21`; unknown avg `161.282` n `1238`
- 4h: commodity avg `0.0163` n `13`; crypto_alt avg `0.7513` n `240`; crypto_major avg `1.3178` n `8`; equity avg `0.4286` n `169`; fx avg `-0.0109` n `6`; index avg `0.04` n `27`; metal avg `0.0261` n `21`; unknown avg `164.8992` n `1214`
- 24h: commodity avg `0.1742` n `13`; crypto_alt avg `1.1006` n `240`; crypto_major avg `1.6252` n `8`; equity avg `0.6168` n `169`; fx avg `0.006` n `6`; index avg `0.0455` n `27`; metal avg `0.0178` n `21`; unknown avg `112.9256` n `1087`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.154`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1452`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1157`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1013`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0989`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0931`, n `668`, weak_sample_signal

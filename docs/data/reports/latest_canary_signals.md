# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T01:52:27.671655+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0125` n `13`; crypto_alt avg `0.0757` n `240`; crypto_major avg `-0.0436` n `8`; equity avg `-0.085` n `169`; fx avg `-0.0052` n `6`; index avg `-0.011` n `27`; metal avg `-0.0329` n `21`; unknown avg `-0.0289` n `1273`
- 1h: commodity avg `-0.0001` n `13`; crypto_alt avg `0.0473` n `240`; crypto_major avg `0.2531` n `8`; equity avg `0.0563` n `169`; fx avg `-0.0088` n `6`; index avg `0.0033` n `27`; metal avg `-0.0422` n `21`; unknown avg `0.9685` n `1259`
- 4h: commodity avg `-0.043` n `13`; crypto_alt avg `0.1228` n `240`; crypto_major avg `0.7704` n `8`; equity avg `0.1566` n `169`; fx avg `-0.0323` n `6`; index avg `-0.0014` n `27`; metal avg `-0.0361` n `21`; unknown avg `3.3437` n `1239`
- 24h: commodity avg `-1.3044` n `13`; crypto_alt avg `0.6248` n `240`; crypto_major avg `0.0919` n `8`; equity avg `2.4604` n `169`; fx avg `-0.1491` n `6`; index avg `0.2697` n `27`; metal avg `0.5827` n `21`; unknown avg `7.2214` n `952`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.114`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1123`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1096`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1073`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0938`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0896`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal

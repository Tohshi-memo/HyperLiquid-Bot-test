# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T21:37:34.381917+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0123` n `13`; crypto_alt avg `0.1153` n `240`; crypto_major avg `0.1875` n `8`; equity avg `0.0218` n `169`; fx avg `-0.0005` n `6`; index avg `0.001` n `27`; metal avg `0.0085` n `21`; unknown avg `0.0916` n `1274`
- 1h: commodity avg `0.0262` n `13`; crypto_alt avg `0.0222` n `240`; crypto_major avg `0.1947` n `8`; equity avg `-0.0117` n `169`; fx avg `0.0041` n `6`; index avg `-0.002` n `27`; metal avg `0.0108` n `21`; unknown avg `16.3441` n `1200`
- 4h: commodity avg `0.0175` n `13`; crypto_alt avg `-0.0756` n `240`; crypto_major avg `0.0315` n `8`; equity avg `-0.0013` n `169`; fx avg `0.0185` n `6`; index avg `-0.0076` n `27`; metal avg `0.017` n `21`; unknown avg `3.5903` n `1186`
- 24h: commodity avg `-0.0473` n `13`; crypto_alt avg `-0.0087` n `240`; crypto_major avg `1.3136` n `8`; equity avg `0.3818` n `169`; fx avg `-0.0113` n `6`; index avg `-0.0102` n `27`; metal avg `0.0086` n `21`; unknown avg `1.1813` n `1105`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1597`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1155`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.112`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1085`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1009`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0881`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.082`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0817`, n `668`, weak_sample_signal

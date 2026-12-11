# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T06:22:32.245287+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.019` n `13`; crypto_alt avg `-0.2574` n `240`; crypto_major avg `-0.1409` n `8`; equity avg `-0.1748` n `169`; fx avg `-0.0044` n `6`; index avg `-0.0311` n `27`; metal avg `-0.0413` n `21`; unknown avg `0.2194` n `1274`
- 1h: commodity avg `-0.1358` n `13`; crypto_alt avg `-0.2375` n `240`; crypto_major avg `-0.3301` n `8`; equity avg `-0.1396` n `169`; fx avg `-0.0408` n `6`; index avg `-0.0312` n `27`; metal avg `0.0013` n `21`; unknown avg `41.6652` n `1232`
- 4h: commodity avg `-0.3606` n `13`; crypto_alt avg `-0.4895` n `240`; crypto_major avg `-0.7593` n `8`; equity avg `0.0879` n `169`; fx avg `-0.0804` n `6`; index avg `-0.0614` n `27`; metal avg `0.0006` n `21`; unknown avg `1.7584` n `1208`
- 24h: commodity avg `-0.3878` n `13`; crypto_alt avg `-3.145` n `240`; crypto_major avg `-3.7899` n `8`; equity avg `-4.2182` n `169`; fx avg `-0.1857` n `6`; index avg `-0.602` n `27`; metal avg `-1.1939` n `21`; unknown avg `589.861` n `990`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1828`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1618`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1421`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1381`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1216`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1204`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1033`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal

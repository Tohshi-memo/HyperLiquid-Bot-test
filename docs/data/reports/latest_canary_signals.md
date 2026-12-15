# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T23:07:29.482484+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0015` n `13`; crypto_alt avg `-0.1812` n `240`; crypto_major avg `-0.1899` n `8`; equity avg `0.1246` n `169`; fx avg `-0.0046` n `6`; index avg `0.0205` n `27`; metal avg `-0.0119` n `21`; unknown avg `-0.1333` n `1264`
- 1h: commodity avg `0.005` n `13`; crypto_alt avg `-0.0287` n `240`; crypto_major avg `-0.2577` n `8`; equity avg `0.2056` n `169`; fx avg `-0.0039` n `6`; index avg `0.0235` n `27`; metal avg `-0.0206` n `21`; unknown avg `0.4845` n `1262`
- 4h: commodity avg `0.1298` n `13`; crypto_alt avg `0.0267` n `240`; crypto_major avg `-0.706` n `8`; equity avg `-0.4523` n `169`; fx avg `-0.0251` n `6`; index avg `-0.073` n `27`; metal avg `-0.1316` n `21`; unknown avg `0.6965` n `1214`
- 24h: commodity avg `-0.3234` n `13`; crypto_alt avg `0.3865` n `240`; crypto_major avg `0.5623` n `8`; equity avg `-0.5998` n `169`; fx avg `0.2355` n `6`; index avg `-0.2377` n `27`; metal avg `0.3967` n `21`; unknown avg `-0.1323` n `1127`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.161`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1518`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1341`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1295`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1232`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1218`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1204`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1109`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.107`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0962`, n `668`, weak_sample_signal

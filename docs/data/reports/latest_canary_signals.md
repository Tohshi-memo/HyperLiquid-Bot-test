# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T20:37:56.612876+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0096` n `13`; crypto_alt avg `0.0963` n `240`; crypto_major avg `0.0002` n `8`; equity avg `-0.0524` n `170`; fx avg `-0.0022` n `6`; index avg `-0.0064` n `27`; metal avg `0.0282` n `21`; unknown avg `2.2028` n `1279`
- 1h: commodity avg `0.0589` n `13`; crypto_alt avg `0.0327` n `240`; crypto_major avg `0.2499` n `8`; equity avg `0.1999` n `170`; fx avg `0.0172` n `6`; index avg `0.029` n `27`; metal avg `-0.001` n `21`; unknown avg `20.5275` n `1249`
- 4h: commodity avg `-0.0116` n `13`; crypto_alt avg `1.172` n `240`; crypto_major avg `0.9683` n `8`; equity avg `0.5849` n `170`; fx avg `0.0048` n `6`; index avg `0.1079` n `27`; metal avg `0.269` n `21`; unknown avg `251.999` n `1246`
- 24h: commodity avg `0.2561` n `13`; crypto_alt avg `6.0123` n `240`; crypto_major avg `5.6586` n `8`; equity avg `5.017` n `170`; fx avg `-0.1165` n `6`; index avg `0.4789` n `27`; metal avg `0.8431` n `21`; unknown avg `288.3838` n `1098`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1915`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1872`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1781`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1626`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1572`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1403`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0774`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0763`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal

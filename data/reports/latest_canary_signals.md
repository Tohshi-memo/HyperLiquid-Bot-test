# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T17:23:02.185120+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0648` n `13`; crypto_alt avg `-0.226` n `240`; crypto_major avg `-0.2754` n `8`; equity avg `-0.0354` n `188`; fx avg `-0.0043` n `6`; index avg `-0.0209` n `27`; metal avg `-0.007` n `21`; unknown avg `0.5248` n `1296`
- 1h: commodity avg `0.0774` n `13`; crypto_alt avg `-0.1293` n `240`; crypto_major avg `-0.2469` n `8`; equity avg `0.1233` n `188`; fx avg `-0.0185` n `6`; index avg `-0.026` n `27`; metal avg `-0.0126` n `21`; unknown avg `0.043` n `1268`
- 4h: commodity avg `0.046` n `13`; crypto_alt avg `-0.8322` n `240`; crypto_major avg `-0.1515` n `8`; equity avg `-0.7384` n `187`; fx avg `-0.0287` n `6`; index avg `-0.1388` n `27`; metal avg `-0.1026` n `21`; unknown avg `-0.6449` n `1256`
- 24h: commodity avg `0.0662` n `13`; crypto_alt avg `-3.7275` n `240`; crypto_major avg `-2.9487` n `8`; equity avg `-0.1273` n `187`; fx avg `-0.1263` n `6`; index avg `-0.0569` n `27`; metal avg `-0.215` n `21`; unknown avg `-0.9853` n `858`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1299`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0881`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0763`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0713`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0672`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0637`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0585`, n `668`, weak_sample_signal
